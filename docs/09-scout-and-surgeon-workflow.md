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
  - Structured **line spans** for precise slice extraction in later stages.

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — `Qwen2.5-Coder-14B`)

**What it does:** Acts as the Tier-1 Tactician — reads the map and the user's task, then identifies the *minimal* set of files and line ranges that need editing.

- Receives the compact Markdown map and the task description.
- Returns strict JSON: `{"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}`.
- `mapper_client.slice_lines()` extracts numbered code slices from the repo. When a file is ≤ 140 lines, the **full file** is returned to preserve surrounding block context.
- The Scout client is configured with `temperature=0.0` and `max_tokens=1024` for deterministic, focused output.

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — `Qwen2.5-32B`)

**What it does:** The heavy-lifting code generator. Receives the Contract Map and exact code slices, then produces verbatim `search` / `replace` hunks.

- Output format: `{"summary": "...", "edits": [...]}`.
- Each edit contains a `search` block (the exact existing code to find) and a `replace` block (the new code).
- Includes a **1-shot automatic self-heal retry** if a search block fails to match on the first pass — the Surgeon gets a second chance to produce a correct match.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies edits in an isolated sandbox, verifies correctness, and stages the result for human review.

- `verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`).
- Edits are applied using **whitespace-tolerant span matching** and **automatic indentation alignment**.
- The patched tree is re-POSTed to `orin-nano:8003/map` for re-analysis.
- **Rejection criteria:**
  - Any patch that introduces a `PYTHON_SYNTAX_ERROR` is rejected outright.
  - Broken HTML/JS/FastAPI contracts are reported.
- Verified unified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the human operator and waits for explicit approval before touching live files.

- Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons.
- The approval endpoint is `POST /api/approve-patch`.
- Live repository files are **only** updated after explicit user approval.
- After approval, `reload_registry()` performs automatic hot-reloading so changes take effect immediately.

---

## How It Is Deployed and Wired Together

### Host: `ai-master` (Orchestrator)

| Detail | Value |
|--------|-------|
| IP | `192.168.1.102` |
| CPU | Intel i5-8500T (6 cores, 2.10 GHz) |
| RAM | 16 GB DDR4 (one slot populated) |
| GPU | None (CPU-only orchestrator) |
| OS User | `maynard` |
| Runner directory | `/home/maynard/lab-runner` |
| Web UI port | `8090` |

### Deployment via Ansible (`ai-master.yml`)

The `ai-master.yml` playbook provisions the orchestrator:

1. **System packages:** Installs `ansible`, `git`, `jq`, `python3-venv`.
2. **Directory structure:** Creates `~/lab-runner/tools/` and `~/.config/systemd/user/`.
3. **Python venv:** Creates `~/lab-runner/.venv` and installs `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs`.
4. **Shell aliases:** Adds `lab` and `lab-tool` aliases to `.bashrc`.
5. **Systemd linger:** Enables linger for `maynard` so user services persist across reboots.
6. **Systemd unit:** Deploys `raphael.service` as a user-level systemd unit:

```ini
[Unit]
Description=Raphael Homelab Web Runner
After=network.target

[Service]
WorkingDirectory=/home/maynard/lab-runner
Environment="THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json"
ExecStart=/home/maynard/lab-runner/.venv/bin/uvicorn web:app --host 127.0.0.1 --port 8090
Restart=always
RestartSec=3

[Install]
WantedBy=default.target
```

### Network & Port Map

| Node | IP | Port | Role |
|------|----|------|------|
| `ai-master` | `192.168.1.102` | `8090` | Web UI + pipeline orchestrator |
| `orin-nano` | `192.168.1.116` | `8003` | AST/Contract mapper (`POST /map`) |
| `z170n` | `192.168.1.103` | `8080` | Scout LLM (Qwen2.5-Coder-14B) |
| `agx-orin` | `192.168.1.128` | `8080` | Surgeon LLM (Qwen2.5-32B) |

### Data Flow Summary

1. **Tarball** flows `ai-master` → `orin-nano` (Stage 1).
2. **Markdown map + spans** flow `orin-nano` → `ai-master` → `z170n` (Stage 2).
3. **Slices** flow `ai-master` → `agx-orin` (Stage 3).
4. **Search/replace hunks** flow `agx-orin` → `ai-master` → `orin-nano` for verification (Stage 4).
5. **Unified diff** is staged to `.pending_tools/` and surfaced in the web UI (Stage 5).
6. **Approved patch** is applied to live files and hot-reloaded.

---

## Key Design Principles

- **No disk writes until approval** — all edits are sandboxed in `/tmp/raphael_surgery_*`.
- **Deterministic LLM calls** — Scout uses `temperature=0.0` for reproducible slice selection.
- **Self-healing** — the Surgeon gets one automatic retry if its search block doesn't match.
- **Contract-aware** — verification checks not just Python syntax but also HTML/JS/FastAPI route contracts and JSON/YAML key structures.
- **Minimal context** — the Scout selects only the files and line ranges needed, keeping token usage low and edit precision high.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:43 UTC.*
