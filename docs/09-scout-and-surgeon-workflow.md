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

**What it does:** Builds a structured understanding of the entire repository so downstream LLMs don't need to see raw source code.

**How it works:**

1. `mapper_client.build_repo_tarball()` packages the live working directory **in memory**, excluding `.git`, `venv`, `__pycache__`, and `*.log` files.
2. The tarball is streamed to `POST /map` on `orin-nano:8003`.
3. `orin-nano` parses the codebase and returns two artifacts:
   - A **compact Markdown AST/Contract map** — a human-readable summary of Python ASTs, HTML/CSS/JS web contracts, and JSON/YAML key maps.
   - **Structured line spans** — precise line-range metadata used for surgical slicing in later stages.

This map is the single source of truth for what exists in the repo and where everything lives.

---

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080`)

**What it does:** Acts as a **Tier-1 Tactician** — it reads the compact map and the user's task, then identifies the *minimal* set of files and line ranges that need to change.

**How it works:**

- The Scout prompt instructs the model to return **strict JSON only**:
  ```json
  {"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}
  ```
- The model runs at `temperature=0.0` with `max_tokens=1024` for deterministic, focused output.
- `mapper_client.slice_lines()` then extracts the actual numbered code slices from the repo. If a file is **≤ 140 lines**, the full file is returned to preserve surrounding block context.

The Scout never generates edits — it only decides *where* edits are needed.

---

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080`)

**What it does:** Acts as the **Tier-2 Editor** — it receives the Contract Map and exact code slices, then generates verbatim `search` / `replace` hunks.

**How it works:**

- Input: the Markdown map + the numbered code slices from Stage 2.
- Output: structured JSON with a summary and an array of edits:
  ```json
  {"summary": "...", "edits": [...]}
  ```
- Each edit is a **verbatim search/replace pair** — the exact text to find and the exact text to substitute.
- **Self-heal retry:** If a search block fails to match on the first pass, the pipeline automatically retries once with a 1-shot self-heal mechanism.

The Surgeon uses `Qwen2.5-32B` for higher reasoning capacity compared to the Scout's 14B model.

---

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies the proposed edits in an isolated sandbox, verifies correctness, and stages the result — all without touching the live repository.

**How it works:**

1. `verify_and_diff_edits()` copies the entire repository into a temporary directory (`/tmp/raphael_surgery_*`).
2. Edits are applied using **whitespace-tolerant span matching** with automatic indentation alignment.
3. The patched tree is re-POSTed to `orin-nano:8003/map` for a second AST/contract scan.
4. **Rejection rules:**
   - Any patch introducing a `PYTHON_SYNTAX_ERROR` is **rejected outright**.
   - Any broken HTML/JS/FastAPI contracts are **reported** as warnings.
5. Verified unified diffs are written to:
   ```
   ~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json
   ```

This stage is the safety net — nothing reaches disk until it passes verification.

---

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the human operator and waits for explicit approval before touching any live file.

**How it works:**

- Raphael's web UI (served by `uvicorn` on `ai-master:8090`) renders the unified diff with two buttons:
  - **Approve & Apply Patch** — triggers `POST /api/approve-patch`, which writes the verified edits to the live repository files.
  - **Discard** — removes the pending patch.
- After successful application, `reload_registry()` is called automatically to **hot-reload** any affected services without a full restart.

---

## Deployment & Wiring

### How `ai-master` Runs the Pipeline

The `ai-master` node is provisioned via an Ansible playbook (`ai-master.yml`) that:

1. **Installs dependencies** into a Python venv at `~/lab-runner/.venv` (including `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs`).
2. **Deploys a systemd user service** (`raphael.service`) that runs:
   ```
   uvicorn web:app --host 127.0.0.1 --port 8090
   ```
   with `Restart=always` and `RestartSec=3`.
3. **Enables linger** for user `maynard` so the service persists across reboots.
4. Sets `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` as an environment variable.

The Scout and Surgeon LLM endpoints are accessed via OpenAI-compatible client libraries (`base_url` pointing to `z170n:8080` and `agx-orin:8080`), with `api_key="none"` and `Accept-Encoding: identity` headers.

### Data Flow Summary

| Step | From | To | Payload |
|------|------|----|---------|
| 1 | `ai-master` | `orin-nano:8003` | Repo tarball → `POST /map` |
| 2 | `ai-master` | `z170n:8080` | Markdown map + task prompt |
| 3 | `ai-master` | `agx-orin:8080` | Contract map + code slices |
| 4 | `ai-master` | `orin-nano:8003` | Patched tree → `POST /map` (re-verify) |
| 5 | `ai-master` | Human (web UI) | Unified diff → approve/discard |

### Key Design Principles

- **No blind writes:** Every edit passes through sandbox verification before staging.
- **Minimal context:** The Scout selects only the files and lines that matter, keeping LLM context windows focused.
- **Deterministic models:** Both LLM calls use `temperature=0.0` for reproducible results.
- **Human-in-the-loop:** The final gate is always a human decision — the pipeline stages everything but never auto-applies.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:46 AM EST.*
