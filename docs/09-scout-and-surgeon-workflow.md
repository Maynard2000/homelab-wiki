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

**What it does:** Builds a structured understanding of the entire repository so downstream stages can reason about code without seeing every line.

`mapper_client.build_repo_tarball()` packages the live working directory in memory, excluding `.git`, `venv`, `__pycache__`, and `*.log` files. The tarball is streamed to `POST /map` on `orin-nano`. The mapper returns a compact Markdown AST/Contract map plus structured line spans covering:

- **Python AST** — function/class structure, imports, decorators
- **HTML/CSS/JS Web Contract** — template structure, route bindings
- **JSON/YAML key map** — configuration schemas

This map is the shared ground truth for all subsequent stages.

---

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — `Qwen2.5-Coder-14B`)

**What it does:** Acts as a Tier-1 Tactician. Given the compact map and the user's task description, it identifies the **minimal** set of files and line ranges that need to change — nothing more.

The Scout receives a prompt instructing it to return strict JSON:

```json
{"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}
```

The `scout_client` is an OpenAI-compatible client pointed at `z170n`'s endpoint with `temperature=0.0` and `max_tokens=1024` for deterministic output.

After the Scout responds, `mapper_client.slice_lines()` extracts the actual numbered code slices from the repository. If a target file is ≤ 140 lines, the full file is returned to preserve surrounding block context.

---

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — `Qwen2.5-32B`)

**What it does:** The Tier-2 Editor. Receives the Contract Map and exact code slices, then generates verbatim `search` / `replace` hunks:

```json
{"summary": "...", "edits": [...]}
```

The 32B model is used here because edit generation requires deeper reasoning about cross-file contracts and syntax correctness. If a search block fails to match on the first pass, the pipeline includes a **1-shot automatic self-heal retry** — the Surgeon gets one chance to correct its search pattern before the edit is rejected.

---

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies edits in an isolated sandbox and verifies correctness before anything touches the live repo.

`verify_and_diff_edits()` performs these steps:

1. **Copies** the repository into a temporary directory (`/tmp/raphael_surgery_*`)
2. **Applies edits** using whitespace-tolerant span matching and automatic indentation alignment
3. **Re-POSTs** the patched tree to `orin-nano:8003/map` for re-analysis
4. **Rejects** any patch that introduces a `PYTHON_SYNTAX_ERROR`
5. **Reports** any broken HTML/JS/FastAPI contracts
6. **Writes** verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`

This stage is the safety net — no syntactically broken or contract-violating code ever reaches the approval gate.

---

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the operator and waits for explicit approval.

Raphael renders the unified diff in the web UI with two buttons:

- **Approve & Apply Patch** — triggers `POST /api/approve-patch`, which writes the changes to the live repository files
- **Discard** — removes the pending patch

Live repository files are **only** updated after explicit user approval. Once applied, `reload_registry()` hot-reloads the affected services automatically.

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
| **Restart policy** | `always`, 3-second delay |
| **Python venv** | `~/lab-runner/.venv` with `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs` |
| **Linger** | Enabled via `loginctl enable-linger maynard` so the service persists across reboots |

The Ansible playbook (`ai-master.yml`) provisions all of this: it installs system packages (`ansible`, `git`, `jq`, `python3-venv`), creates the directory structure, builds the virtualenv, deploys the systemd unit, and ensures the service is enabled and running.

### Data Flow Summary

| Step | From | To | Protocol | Payload |
|------|------|----|----------|---------|
| 1 | `ai-master` | `orin-nano:8003` | HTTP POST `/map` | Repo tarball (in-memory) |
| 2 | `ai-master` | `z170n:8080` | OpenAI-compatible chat API | Map + task prompt |
| 3 | `ai-master` | `agx-orin:8080` | OpenAI-compatible chat API | Map + code slices |
| 4 | `ai-master` | `orin-nano:8003` | HTTP POST `/map` | Patched tree tarball |
| 5 | `ai-master` | User (browser) | HTTP `:8090` | Unified diff in web UI |

### Key Design Decisions

- **No GPU on `ai-master`** — it orchestrates but never runs inference; all LLM work is offloaded to `z170n` (14B) and `agx-orin` (32B).
- **Deterministic outputs** — `temperature=0.0` on both Scout and Surgeon calls ensures reproducible results.
- **Sandbox isolation** — edits are applied in `/tmp/raphael_surgery_*`, never in-place, until human approval.
- **Contract-aware verification** — the re-mapping in Stage 4 catches not just syntax errors but also broken cross-file contracts (e.g., a renamed function that breaks an import elsewhere).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:46 UTC.*
