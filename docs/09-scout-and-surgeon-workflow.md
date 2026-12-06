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

## Cluster Nodes & Ports

| Node | IP | Role | Port | Model / Service |
|------|----|------|------|-----------------|
| `ai-master` | `192.168.1.102` | Orchestrator & web UI | `8090` | Raphael web runner (uvicorn) |
| `orin-nano` | `192.168.1.116` | AST mapper & verifier | `8003` | Code parser / contract checker |
| `z170n` | `192.168.1.103` | Scout (Tier-1 Tactician) | `8080` | `Qwen2.5-Coder-14B` |
| `agx-orin` | `192.168.1.128` | Surgeon (Tier-2 Editor) | `8080` | `Qwen2.5-32B` |

---

## Stage-by-Stage Breakdown

### Stage 1 — Map (`orin-nano`, `192.168.1.116:8003`)

**What it does:** Builds a structured understanding of the entire repository without touching disk on the orchestrator.

- `mapper_client.build_repo_tarball()` packages the live working directory **in memory**, excluding `.git`, `venv`, `__pycache__`, and `*.log` files.
- The tarball is streamed to `POST /map` on `orin-nano`.
- `orin-nano` parses the codebase and returns:
  - A compact **Markdown AST/Contract map** (Python function signatures, HTML/JS/FastAPI route contracts, JSON/YAML key structures).
  - Structured **line spans** for precise targeting.

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — `Qwen2.5-Coder-14B`)

**What it does:** Reads the map and the user's task, then identifies the *minimal* set of files and line ranges that need editing.

- Receives the compact map and user task via a structured prompt.
- Returns strict JSON: `{"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}`.
- `mapper_client.slice_lines()` extracts numbered code slices from the repo. When a file is ≤ 140 lines, the **full file** is returned to preserve surrounding block context.
- The Scout client is configured with `temperature=0.0` and `max_tokens=1024` for deterministic output, connecting via the OpenAI-compatible API at `Z170N_LLM_URL` with a 120-second timeout.

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — `Qwen2.5-32B`)

**What it does:** Generates the actual code edits as verbatim search/replace hunks.

- Receives the Contract Map and exact code slices from Stage 2.
- Produces structured output: `{"summary": "...", "edits": [...]}` where each edit contains a `search` block (the exact text to find) and a `replace` block (the new text).
- Includes a **1-shot automatic self-heal retry** if a search block fails to match on the first pass — the Surgeon gets a second chance to produce a correct match.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies edits in an isolated sandbox, verifies correctness, and stages the result for human review.

- `verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`).
- Edits are applied using **whitespace-tolerant span matching** and **automatic indentation alignment**.
- The patched tree is re-POSTed to `orin-nano:8003/map` for re-parsing.
- **Rejection criteria:**
  - Any patch introducing a `PYTHON_SYNTAX_ERROR` is rejected outright.
  - Broken HTML/JS/FastAPI contracts are reported.
- Verified unified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the human operator and applies changes only on explicit approval.

- Raphael renders the unified diff in the web UI with two buttons: **Approve & Apply Patch** and **Discard**.
- The approval action hits `POST /api/approve-patch`.
- Live repository files are **only updated after explicit user approval**.
- After applying, `reload_registry()` hot-reloads the affected services automatically.

---

## Deployment & Wiring

### How `ai-master` Runs the Pipeline

The `ai-master` node (Intel i5-8500T, 16 GB DDR4, no GPU) serves as the control plane. It is provisioned via an Ansible playbook (`ai-master.yml`) that:

1. **Installs system packages:** `ansible`, `git`, `jq`, `python3-venv`.
2. **Creates the directory structure:** `~/lab-runner/`, `~/lab-runner/tools/`, and `~/.config/systemd/user/`.
3. **Sets up a Python venv** at `~/lab-runner/.venv` with dependencies: `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs`.
4. **Deploys a systemd user service** (`raphael.service`) that runs:
   ```
   uvicorn web:app --host 127.0.0.1 --port 8090
   ```
   with `Restart=always` and `RestartSec=3`.
5. **Enables systemd linger** for user `maynard` so services persist across reboots.

The Scout & Surgeon pipeline is invoked as a tool call within this web runner. When a user (or Raphael itself) triggers an edit task, `scout_and_surgery.py` orchestrates the full 5-stage flow, making HTTP calls to `orin-nano`, `z170n`, and `agx-orin` in sequence.

### Data Flow Summary

| Step | From | To | Protocol | Payload |
|------|------|----|----------|---------|
| 1 | `ai-master` | `orin-nano:8003` | HTTP POST `/map` | Tarball of repo |
| 2 | `ai-master` | `z170n:8080` | OpenAI-compatible chat | Map + task prompt |
| 3 | `ai-master` | `agx-orin:8080` | OpenAI-compatible chat | Map + code slices |
| 4 | `ai-master` | `orin-nano:8003` | HTTP POST `/map` | Patched repo tarball |
| 5 | `ai-master` (web UI) | Human | Browser | Unified diff + approve/discard |

### Key Design Decisions

- **No disk writes until approval:** All intermediate work happens in memory or `/tmp` sandboxes. The live repo is untouched until Stage 5.
- **Deterministic LLM calls:** Scout uses `temperature=0.0` to ensure reproducible slice selection.
- **Self-healing:** The Surgeon's 1-shot retry reduces failures from whitespace or indentation mismatches without human intervention.
- **Contract verification:** Re-posting the patched tree through the mapper catches syntax errors and broken cross-file contracts before staging, not after deployment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:48 UTC.*
