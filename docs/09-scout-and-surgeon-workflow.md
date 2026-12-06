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
  - Structured **line spans** for precise later slicing.

This map is the single source of truth for all downstream stages.

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — `Qwen2.5-Coder-14B`)

**What it does:** Acts as the Tier-1 Tactician, identifying the minimal set of files and line ranges that need to change.

- Receives the compact Markdown map and the user's task description.
- Returns strict JSON: `{"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}`.
- The Scout client is configured with `temperature=0.0` and `max_tokens=1024` for deterministic, focused output.
- `mapper_client.slice_lines()` then extracts numbered code slices from the repo. When a file is ≤ 140 lines, the **full file** is returned to preserve surrounding block context.

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — `Qwen2.5-32B`)

**What it does:** The Tier-2 Surgeon generates the actual code edits.

- Receives the Contract Map and exact code slices from Stage 2.
- Produces verbatim `search` / `replace` hunks: `{"summary": "...", "edits": [...]}`.
- Includes a **1-shot automatic self-heal retry** if a search block fails to match on the first pass — giving the pipeline resilience against minor whitespace or context drift.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies edits in an isolated sandbox and verifies correctness before anything touches the live repo.

- `verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`).
- Edits are applied using **whitespace-tolerant span matching** and automatic indentation alignment.
- The patched tree is re-POSTed to `orin-nano:8003/map` for a second AST pass.
- **Rejection criteria:**
  - Any patch that introduces a `PYTHON_SYNTAX_ERROR` is rejected outright.
  - Broken HTML/JS/FastAPI contracts are reported.
- Verified unified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the human operator and waits for explicit approval.

- The web UI renders the unified diff with **Approve & Apply Patch** and **Discard** buttons.
- Approval triggers `POST /api/approve-patch`.
- Live repository files are **only** updated after explicit user approval.
- After applying, `reload_registry()` hot-reloads the affected services automatically.

---

## Deployment & Wiring

### How It Runs on `ai-master`

The `ai-master` node (Intel i5-8500T, 16 GB DDR4, no GPU) serves as the **orchestration control plane**. It does not run any LLM inference locally.

| Component | Detail |
|-----------|--------|
| **User** | `maynard` (systemd linger enabled for persistence across reboots) |
| **Working directory** | `/home/maynard/lab-runner` |
| **Python venv** | `/home/maynard/lab-runner/.venv` |
| **Key dependencies** | `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs` |
| **Web service** | `raphael.service` (user-scoped systemd unit) |
| **Port** | `8090` (bound to `127.0.0.1`) |
| **ExecStart** | `uvicorn web:app --host 127.0.0.1 --port 8090` |
| **State path** | `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` |
| **Restart policy** | `Restart=always`, `RestartSec=3` |

### Ansible Playbook (`ai-master.yml`)

The playbook provisions everything:

1. Installs system packages (`ansible`, `git`, `jq`, `python3-venv`).
2. Creates `~/lab-runner/tools/` and `~/.config/systemd/user/` directories.
3. Builds the Python venv and installs pip dependencies.
4. Adds shell aliases (`lab`, `lab-tool`) to `.bashrc`.
5. Enables systemd linger for `maynard`.
6. Deploys `raphael.service` and enables it.
7. Disables retired services (`hermes-*`, `skillclaw-*`).

### Network Topology

| Node | IP | Port | Role | Model |
|------|----|------|------|-------|
| `ai-master` | `192.168.1.102` | `8090` (web UI) | Orchestrator | None (CPU only) |
| `orin-nano` | `192.168.1.116` | `8003` | AST Mapper | N/A (parser service) |
| `z170n` | `192.168.1.103` | `8080` | Scout (Tactician) | `Qwen2.5-Coder-14B` |
| `agx-orin` | `192.168.1.128` | `8080` | Surgeon (Editor) | `Qwen2.5-32B` |

### Data Flow Summary

```
User task → ai-master orchestrator
  → tarball → orin-nano:8003 (AST map)
  → map + task → z170n:8080 (minimal slices)
  → slices + map → agx-orin:8080 (search/replace edits)
  → edits → ai-master sandbox (/tmp/raphael_surgery_*)
  → patched tree → orin-nano:8003 (re-verify)
  → verified diff → .pending_tools/ → web UI → human approval → live apply
```

---

## Key Design Decisions

- **No disk writes until approval** — the sandbox pattern prevents accidental corruption.
- **Whitespace-tolerant matching** — reduces false rejections from minor formatting differences.
- **Self-heal retry** — the Surgeon gets one automatic retry if its search block doesn't match, avoiding full pipeline restarts.
- **Full-file fallback for small files** — files ≤ 140 lines are sent whole to the Surgeon to preserve block context.
- **Deterministic Scout** — `temperature=0.0` ensures reproducible slice selection.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:59 UTC.*
