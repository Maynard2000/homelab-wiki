# Scout & Surgeon AST Code-Editing Workflow

## Overview

The **Scout & Surgeon** pipeline is Raphael's multi-file code-editing system. It enables safe, deterministic edits across repositories (`~/lab-runner`, `~/homelab-iac`, and future edge/microcontroller repos) by distributing work across three GPU-equipped nodes in the homelab cluster. No file is ever modified on disk until a human explicitly approves the staged diff through the web UI.

The pipeline lives in two Python modules:

| Module | Location | Role |
|--------|----------|------|
| `scout_and_surgery.py` | `~/lab-runner/tools/` | Orchestrates the full 5-stage pipeline |
| `mapper_client.py` | `~/lab-runner/tools/` | Builds tarballs, extracts code slices, posts to the mapper |

---

## Architecture at a Glance

```
┌─────────────┐    tarball     ┌──────────────┐   AST map    ┌─────────────┐
│  ai-master   │───POST /map──▶│  orin-nano    │───Markdown──▶│   z170n     │
│  (orchestr.) │               │  :8003        │   + spans    │  :8080 (14B)│
└──────┬──────┘               └──────────────┘              └──────┬──────┘
       │                                                            │
       │  slices + map                                             │ slices
       │                                                          ▼
       │                                               ┌─────────────────┐
       │                                               │    agx-orin     │
       │                                               │  :8080 (32B)    │
       │                                               └────────┬────────┘
       │                                                        │ edits
       ▼                                                        ▼
  verify & stage  ◀─────────────────────────────────────────────┘
       │
       ▼
  Human Approval Gate (web UI)
```

---

## Stage-by-Stage Breakdown

### Stage 1 — Map (`orin-nano`, `192.168.1.116:8003`)

**What it does:** Builds a structured understanding of the entire repository without touching disk on the orchestrator.

- `mapper_client.build_repo_tarball()` packages the live working directory **in memory**, excluding `.git`, `venv`, `__pycache__`, and `*.log` files.
- The tarball is streamed to `POST /map` on `orin-nano`.
- `orin-nano` parses the codebase and returns:
  - A compact **Markdown AST/Contract map** (Python function signatures, HTML/JS/FastAPI route contracts, JSON/YAML key structures).
  - Structured **line spans** for precise slicing.

This map is the single source of truth for downstream stages — it tells the Scout exactly what exists and where.

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — Qwen2.5-Coder-14B)

**What it does:** Acts as a "Tier-1 Tactician" — identifies the **minimal** set of files and line ranges needed to implement the task.

- Receives the compact map and the user's task description.
- Returns strict JSON: `{"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}`.
- `mapper_client.slice_lines()` then extracts numbered code slices from the repo. If a file is ≤ 140 lines, the **full file** is returned to preserve surrounding block context.

The Scout runs at `temperature=0.0` with a 120-second timeout and a 1024-token max, ensuring deterministic, minimal selections.

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — Qwen2.5-32B)

**What it does:** Generates the actual code edits as verbatim search/replace hunks.

- Receives the full Contract Map and the exact code slices from Stage 2.
- Produces structured output: `{"summary": "...", "edits": [...]}` where each edit contains a `search` block (exact text to find) and a `replace` block (new text).
- Includes a **1-shot automatic self-heal retry** — if a search block fails to match on the first pass, the Surgeon gets one chance to correct it.

The larger 32B model handles this stage because it requires the most precise code generation.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies edits in an isolated sandbox and verifies correctness before anything touches the real repo.

- `verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`).
- Edits are applied using **whitespace-tolerant span matching** with automatic indentation alignment.
- The patched tree is re-POSTed to `orin-nano:8003/map` for re-analysis.
- **Rejection criteria:**
  - Any patch introducing a `PYTHON_SYNTAX_ERROR` is rejected outright.
  - Broken HTML/JS/FastAPI contracts are reported.
- Verified unified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the diff to the user and waits for explicit approval.

- Raphael renders the unified diff in the web UI with two buttons: **Approve & Apply Patch** and **Discard**.
- Approval triggers `POST /api/approve-patch`, which applies changes to the live repository.
- After applying, `reload_registry()` hot-reloads the affected tools/services automatically.

---

## Deployment & Wiring

### Host: `ai-master` (`192.168.1.102`)

The orchestrator runs on `ai-master`, a Lenovo ThinkCentre with an Intel i5-8500T (6 cores, 16 GB DDR4). It hosts:

| Component | Port | Purpose |
|-----------|------|---------|
| `raphael.service` (systemd user unit) | `8090` | FastAPI web UI (`web:app` via uvicorn) |
| `scout_and_surgery.py` | — | Invoked as a tool by the runner |

**Deployment via Ansible (`ai-master.yml`):**

- Installs `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs` into `~/lab-runner/.venv`.
- Deploys `raphael.service` as a systemd user unit with `Restart=always` and `RestartSec=3`.
- Enables systemd linger for user `maynard` so services persist across reboots.
- Sets `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` as an environment variable.

### Host: `orin-nano` (`192.168.1.116:8003`)

Runs the **mapper service** — a FastAPI endpoint that accepts tarballs and returns AST/contract analysis. Used in both Stage 1 (initial map) and Stage 4 (verification re-map).

### Host: `z170n` (`192.168.1.103:8080`)

Runs **Qwen2.5-Coder-14B** via an OpenAI-compatible API. Used exclusively for the Scout stage. The client connects with `api_key="none"` and `Accept-Encoding: identity` headers.

### Host: `agx-orin` (`192.168.1.128:8080`)

Runs **Qwen2.5-32B** via an OpenAI-compatible API. Used exclusively for the Surgeon stage — the heaviest inference workload.

---

## Data Flow Summary

| Step | From | To | Payload |
|------|------|----|---------|
| 1 | `ai-master` | `orin-nano:8003` | Repo tarball → Markdown AST map + line spans |
| 2 | `ai-master` | `z170n:8080` | Map + task → JSON slice selections |
| 3 | `ai-master` | `agx-orin:8080` | Map + slices → search/replace edit hunks |
| 4 | `ai-master` | `orin-nano:8003` | Patched tree tarball → syntax/contract verification |
| 5 | `ai-master` (web UI) | User | Unified diff → approve/discard decision |

---

## Key Design Principles

1. **No blind writes** — every edit passes through sandbox verification before staging.
2. **Minimal context** — the Scout selects only necessary slices, keeping token usage low on the 14B model.
3. **Self-healing** — the Surgeon gets one automatic retry if its search blocks don't match.
4. **Human-in-the-loop** — nothing reaches disk without explicit UI approval.
5. **Contract-aware** — cross-file dependencies (FastAPI routes, HTML/JS bindings, YAML keys) are verified, not just syntax.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:34 UTC.*
