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

**What it does:** Builds a structured understanding of the entire repository so downstream LLMs never need to see raw source files.

**How it works:**

1. `mapper_client.build_repo_tarball()` packages the live working directory **in memory**, excluding `.git`, `venv`, `__pycache__`, and `*.log` files.
2. The tarball is streamed to `POST /map` on `orin-nano:8003`.
3. `orin-nano` parses the code and returns two artifacts:
   - A **compact Markdown AST/Contract map** — a human-readable summary of Python ASTs, HTML/CSS/JS web contracts, and JSON/YAML key maps.
   - **Structured line spans** — precise line-number ranges for every function, class, and block.

This map is the single source of truth for the rest of the pipeline. The Scout and Surgeon never see the full repo; they work from this map and targeted slices.

---

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — `Qwen2.5-Coder-14B`)

**What it does:** Acts as the **Tier-1 Tactician**. Given the compact map and the user's task description, it identifies the *minimal* set of files and line ranges that need to change.

**How it works:**

1. `scout_and_surgery.py` constructs a prompt containing the task and the Markdown map, then calls `z170n` via the OpenAI-compatible API (`base_url=Z170N_LLM_URL`, `temperature=0.0`, `max_tokens=1024`).
2. The model returns strict JSON:
   ```json
   {"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}
   ```
3. `mapper_client.slice_lines()` extracts numbered code slices from the repo. If a file is **≤ 140 lines**, the full file is returned to preserve surrounding block context.

The Scout's job is deliberately narrow — it selects *what* to edit, never *how* to edit it.

---

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — `Qwen2.5-32B`)

**What it does:** The **Tier-2 Editor**. Receives the Contract Map and exact code slices, then generates verbatim search/replace hunks.

**How it works:**

1. The Surgeon receives the map and slices from Stage 2.
2. It produces structured edits:
   ```json
   {"summary": "...", "edits": [{"file": "...", "search": "...", "replace": "..."}]}
   ```
3. **Self-heal retry:** If a `search` block fails to match on the first pass, the pipeline automatically retries once with adjusted context. This handles minor whitespace or indentation drift without human intervention.

The 32B model on `agx-orin` is chosen for this stage because generating correct search/replace hunks requires strong code-generation fidelity.

---

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies edits in a throwaway sandbox, verifies correctness, and stages the result — all without touching the live repo.

**How it works:**

1. `verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`).
2. Edits are applied using **whitespace-tolerant span matching** with automatic indentation alignment.
3. The patched tree is re-POSTed to `orin-nano:8003/map` for a second AST pass.
4. **Rejection criteria:**
   - Any patch introducing a `PYTHON_SYNTAX_ERROR` is rejected outright.
   - Broken HTML/JS/FastAPI contracts are reported.
5. Verified unified diffs are written to:
   ```
   ~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json
   ```

This stage is the safety net — no syntactically broken code ever reaches the approval gate.

---

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the user and waits for explicit approval before any file is modified.

**How it works:**

1. Raphael's web UI (served by `uvicorn` on `ai-master:8090`) renders the unified diff with two buttons:
   - **Approve & Apply Patch** — triggers `POST /api/approve-patch`
   - **Discard** — deletes the pending patch
2. Only after explicit user approval are live repository files updated.
3. Post-approval, `reload_registry()` hot-reloads the affected services automatically.

---

## Deployment & Wiring

### How `ai-master` Runs the Pipeline

The `ai-master` node (Intel i5-8500T, 16 GB DDR4, no GPU) runs the Raphael web runner as a **user-level systemd service**:

| Component | Detail |
|-----------|--------|
| **Service unit** | `~/.config/systemd/user/raphael.service` |
| **ExecStart** | `~/lab-runner/.venv/bin/uvicorn web:app --host 127.0.0.1 --port 8090` |
| **Working directory** | `/home/maynard/lab-runner` |
| **Environment** | `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` |
| **Restart policy** | `Restart=always`, `RestartSec=3` |
| **Python venv** | `~/lab-runner/.venv` (packages: `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs`) |
| **Linger** | Enabled via `loginctl enable-linger maynard` so the service persists across reboots |

The Ansible playbook (`ai-master.yml`) provisions all of this: it installs system packages (`ansible`, `git`, `jq`, `python3-venv`), creates the venv, deploys the systemd unit, and ensures the service is enabled and running. Shell aliases `lab` and `lab-tool` are added to `.bashrc` for quick invocation.

### Data Flow Summary

| Step | From | To | Protocol | Payload |
|------|------|----|----------|---------|
| Map request | `ai-master` | `orin-nano:8003` | HTTP POST `/map` | Repo tarball (in-memory) |
| Map response | `orin-nano:8003` | `ai-master` | HTTP response | Markdown AST map + line spans |
| Scout request | `ai-master` | `z170n:8080` | OpenAI-compatible API | Map + task prompt |
| Scout response | `z170n:8080` | `ai-master` | JSON | `{"slices": [...]}` |
| Surgeon request | `ai-master` | `agx-orin:8080` | OpenAI-compatible API | Map + code slices |
| Surgeon response | `agx-orin:8080` | `ai-master` | JSON | `{"summary": "...", "edits": [...]}` |
| Verify request | `ai-master` | `orin-nano:8003` | HTTP POST `/map` | Patched tree tarball |
| Stage diff | `ai-master` | Local disk | File write | `.pending_tools/patch_*.json` |
| Approval | User browser | `ai-master:8090` | HTTP POST `/api/approve-patch` | Approval signal |

### Key Design Decisions

- **No GPU on `ai-master`:** The orchestrator only handles HTTP routing, file I/O, and diff staging — all

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:49 UTC.*
