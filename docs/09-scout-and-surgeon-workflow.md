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

**What it does:** Builds a structured understanding of the entire repository so downstream stages can reason about code without seeing every file.

**How it works:**

1. `mapper_client.build_repo_tarball()` packages the live working directory **in memory**, excluding `.git`, `venv`, `__pycache__`, and `*.log` files.
2. The tarball is streamed to `orin-nano` via `POST /map`.
3. `orin-nano` parses the codebase and returns two artifacts:
   - A **compact Markdown AST/Contract map** — a human-readable summary of Python ASTs, HTML/CSS/JS web contracts, and JSON/YAML key maps.
   - **Structured line spans** — precise line-range metadata used by later stages for surgical extraction.

This map is the single source of structural truth for the entire pipeline. Every downstream stage references it.

---

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — `Qwen2.5-Coder-14B`)

**What it does:** Acts as a Tier-1 Tactician. Given the full repo map and the user's task description, it identifies the **minimal set of files and line ranges** that need to change.

**How it works:**

1. The orchestrator sends a prompt to `z170n`'s OpenAI-compatible API (`base_url=Z170N_LLM_URL`, `temperature=0.0`, `max_tokens=1024`) containing the Markdown map and the task.
2. The model returns strict JSON: `{"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}`.
3. `mapper_client.slice_lines()` then extracts the actual code for each identified range. If a file is **≤ 140 lines**, the full file is returned to preserve surrounding block context.

The Scout never generates edits — it only decides *where* edits are needed. This separation keeps the smaller 14B model focused on a narrow, reliable task.

---

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — `Qwen2.5-32B`)

**What it does:** The Tier-2 Editor. Receives the Contract Map and exact code slices, then generates verbatim `search` / `replace` hunks.

**How it works:**

1. The Surgeon receives the full map plus the numbered code slices from Stage 2.
2. It produces structured output: `{"summary": "...", "edits": [...]}`, where each edit is a search/replace pair targeting exact source text.
3. **Self-heal retry:** If a search block fails to match on the first pass, the pipeline automatically retries once. This handles minor whitespace or formatting drift without human intervention.

The larger 32B model handles this stage because generating precise, verbatim search/replace hunks requires stronger code-generation capability than slice selection.

---

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies the proposed edits in an isolated sandbox, verifies correctness, and stages the result — all without touching the live repository.

**How it works:**

1. `verify_and_diff_edits()` copies the entire repository into a temporary directory (`/tmp/raphael_surgery_*`).
2. Edits are applied using **whitespace-tolerant span matching** with automatic indentation alignment.
3. The patched tree is re-POSTed to `orin-nano:8003/map` for a second AST/contract scan.
4. **Rejection criteria:**
   - Any patch introducing a `PYTHON_SYNTAX_ERROR` is rejected outright.
   - Broken HTML/JS/FastAPI contracts are reported.
5. Verified unified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

This stage is the safety net — no syntactically broken or contract-violating code can reach the approval gate.

---

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the user and waits for explicit approval before any file is modified.

**How it works:**

1. Raphael's web UI (served by `uvicorn` on `ai-master:8090`) renders the unified diff with two buttons: **Approve & Apply Patch** and **Discard**.
2. Approval triggers `POST /api/approve-patch`, which applies the verified diff to the live repository.
3. After applying, `reload_registry()` hot-reloads the affected services automatically.
4. Discarding leaves the repository untouched and clears the pending patch.

**No file is ever modified on disk until this explicit human gate is passed.**

---

## Deployment & Wiring

### How `ai-master` Runs the Pipeline

The `ai-master` node is provisioned via the Ansible playbook `ai-master.yml`:

| Component | Detail |
|-----------|--------|
| **User** | `maynard` (systemd linger enabled for persistence across reboots) |
| **Working directory** | `/home/maynard/lab-runner` |
| **Virtual environment** | `/home/maynard/lab-runner/.venv` (Python venv) |
| **Key dependencies** | `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs` |
| **Systemd unit** | `raphael.service` (user-scoped) |
| **ExecStart** | `uvicorn web:app --host 127.0.0.1 --port 8090` |
| **Environment** | `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` |
| **Restart policy** | `Restart=always`, `RestartSec=3` |

The `scout_and_surgery.py` module is invoked as a tool within the Raphael runner. It communicates with `z170n` and `agx-orin` via OpenAI-compatible API clients (both on port `8080`), and with `orin-nano` via direct HTTP POST to port `8003`. The `openai` Python package is used for LLM calls with `api_key="none"` and `Accept-Encoding: identity` headers to ensure raw, uncompressed responses.

### Data Flow Summary

| Step | From | To | Protocol | Payload |
|------|------|----|----------|---------|
| Map request | `ai-master` | `orin-nano:8003` | HTTP POST `/map` | Repo tarball (in-memory) |
| Map response | `orin-nano:8003` | `ai-master` | HTTP response | Markdown map + line spans |
| Scout request | `ai-master` | `z170n:8080` | OpenAI chat API | Map + task prompt |
| Scout response | `z170n:8080` | `ai-master` | OpenAI chat API | JSON slices |
| Surgeon request | `ai-master` | `agx-orin:8080` | OpenAI chat API | Map + code slices |
| Surgeon response | `agx-orin:8080` | `ai-master` | OpenAI chat API | Search/replace edits |
| Verify request | `ai-master` | `orin-nano:8003` | HTTP POST `/map` | Patched tree tarball |
| Stage diff | `ai-master` | Local disk | File write | `.pending_tools/patch_*.json` |
| Approve | User → `ai-master:8090` | Local disk | `POST /api/approve-patch` | Apply to live repo |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:09 PM EST.*
