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

**What it does:** Builds a structured understanding of the entire repository so downstream LLM stages never have to guess at file structure.

**How it works:**

1. `mapper_client.build_repo_tarball()` packages the live working directory **in memory**, excluding `.git`, `venv`, `__pycache__`, and `*.log` files.
2. The tarball is streamed to `orin-nano` via `POST /map`.
3. `orin-nano` parses the codebase and returns two artifacts:
   - A **compact Markdown AST/Contract map** — a human-readable summary of Python ASTs, HTML/CSS/JS web contracts, and JSON/YAML key maps.
   - **Structured line spans** — precise line-number ranges for every function, class, and template block.

This map is the single source of truth for all subsequent stages. It is passed verbatim to both the Scout and the Surgeon so they operate on the same structural understanding.

---

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080`)

**What it does:** Acts as a **Tier-1 Tactician** — it reads the full repo map and the user's task description, then identifies the *minimal* set of files and line ranges that need to change.

**How it works:**

- The orchestrator (`scout_and_surgery.py`) sends a prompt to `z170n`'s OpenAI-compatible API (`Qwen2.5-Coder-14B`, temperature `0.0`, max 1024 tokens) containing the task and the full Markdown map.
- The Scout returns **strict JSON only**:

```json
{"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}
```

- `mapper_client.slice_lines()` then extracts the actual numbered code for each slice. If a file is **140 lines or fewer**, the entire file is returned to preserve surrounding block context — a deliberate design choice to prevent the Surgeon from making edits that break adjacent logic.

The Scout never generates code. It only selects *where* changes are needed.

---

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080`)

**What it does:** Acts as the **Tier-2 Editor** — it receives the Contract Map and the exact code slices, then generates verbatim `search` / `replace` hunks.

**How it works:**

- The Surgeon (`Qwen2.5-32B`) receives both the full map and the sliced code.
- It outputs structured edits:

```json
{"summary": "...", "edits": [{"file": "...", "search": "...", "replace": "..."}]}
```

- **Self-heal retry:** If a `search` block fails to match the actual file content on the first pass, the pipeline automatically retries once. This handles minor whitespace or formatting drift between the map snapshot and the live file.

The Surgeon is the only stage that produces new code. Its larger model (32B vs. 14B) is reserved for this task because generating correct, contextually-aware replacements demands deeper reasoning than slice selection.

---

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies the Surgeon's edits in an isolated sandbox, verifies correctness, and stages the result — all without touching the live repository.

**How it works:**

1. `verify_and_diff_edits()` copies the entire repository into a temporary directory (`/tmp/raphael_surgery_*`).
2. Edits are applied using **whitespace-tolerant span matching** with automatic indentation alignment.
3. The patched tree is re-POSTed to `orin-nano:8003/map` for a second AST parse.
4. **Rejection criteria:**
   - Any patch that introduces a `PYTHON_SYNTAX_ERROR` is rejected outright.
   - Any broken HTML/JS/FastAPI contracts are reported.
5. Verified unified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

This stage is the safety net. The live repo is never modified here — only the sandbox copy.

---

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the human operator and waits for explicit approval before any file is written to disk.

**How it works:**

- Raphael's web UI (served by `uvicorn` on `ai-master:8090`) renders the unified diff with two buttons:
  - **Approve & Apply Patch** — triggers `POST /api/approve-patch`, which writes the verified changes to the live repository files.
  - **Discard** — deletes the pending patch file.
- After successful application, `reload_registry()` is called automatically to hot-reload any affected Raphael skills or tools without restarting the service.

---

## Deployment & Wiring

### How `ai-master` Runs the Pipeline

The `ai-master` node is provisioned via an Ansible playbook (`ai-master.yml`) that:

1. **Installs system packages:** `ansible`, `git`, `jq`, `python3-venv`.
2. **Creates the Python venv** at `~/lab-runner/.venv` with dependencies: `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs`.
3. **Deploys a systemd user service** (`raphael.service`) that runs:

```ini
ExecStart=~/lab-runner/.venv/bin/uvicorn web:app --host 127.0.0.1 --port 8090
```

The service runs under user `maynard` with `linger` enabled (persists across reboots), auto-restarts on failure (`Restart=always`, `RestartSec=3`), and sets `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` for persistent chat state.

### Data Flow Summary

| Step | From | To | Protocol | Payload |
|------|------|----|----------|---------|
| Map request | `ai-master` | `orin-nano:8003` | HTTP POST `/map` | Repo tarball (in-memory) |
| Map response | `orin-nano` | `ai-master` | HTTP response | Markdown AST map + line spans |
| Scout request | `ai-master` | `z170n:8080` | OpenAI chat API | Map + task prompt |
| Scout response | `z170n` | `ai-master` | OpenAI chat API | JSON slice list |
| Surgeon request | `ai-master` | `agx-orin:8080` | OpenAI chat API | Map + code slices |
| Surgeon response | `agx-orin` | `ai-master` | OpenAI chat API | JSON search/replace edits |
| Verify request | `ai-master` | `orin-nano:8003` | HTTP POST `/map` | Patched sandbox tarball |
| Stage output | `ai-master` | disk | File write | `patch_<repo>_<timestamp>.json` |
| Approval | Browser | `ai-master:8090` | HTTP POST `/api/approve-patch` | Apply or discard |

### Key Design Decisions

- **No live edits without approval.** Every patch goes through sandbox verification and a human gate.
- **Model tiering.** The 14B model handles tactical slice selection (fast, cheap); the 32B model handles surgical code generation (slower, more accurate).
- **Whitespace tolerance.** The span matcher in Stage 4 tolerates indentation drift, reducing false rejections from minor formatting differences.
- **Full-file fallback.** Files ≤140 lines are always sent whole to the Surgeon, preventing context-loss bugs at file boundaries.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:32 AM EST.*
