# Scout & Surgeon AST Code-Editing Workflow

## What Is Installed and Configured

The **Scout & Surgeon** pipeline is a multi-file, AI-assisted code-editing system that lets Raphael safely modify repositories (`~/lab-runner`, `~/homelab-iac`, and future edge/microcontroller repos) across the homelab cluster. No file is ever touched on disk until a human explicitly approves the staged diff through the web UI.

Two Python modules implement the entire pipeline:

| Module | Location | Role |
|--------|----------|------|
| `scout_and_surgery.py` | `~/lab-runner/tools/` | Orchestrates the full 5-stage pipeline |
| `mapper_client.py` | `~/lab-runner/tools/` | Builds tarballs, extracts code slices, posts to AST mapper |

These modules run inside the `lab-runner` Python virtual environment on **ai-master**, provisioned by the Ansible playbook `ai-master.yml`. That playbook installs core dependencies (`openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs`) into `~/lab-runner/.venv` and deploys a user-level systemd unit (`raphael.service`) that keeps the web runner alive on port **8090**.

---

## Cluster Nodes & Ports

| Node | Role in Pipeline | Model / Service |
|------|------------------|-----------------|
| `ai-master` (`192.168.1.102`) | Orchestrator, web UI, sandbox verification | Raphael web runner (uvicorn) |
| `orin-nano` (`192.168.1.116`) | AST mapper & contract verifier | Code parser / contract checker |
| `z170n` (`192.168.1.103`) | Scout (Tier-1 Tactician) | `Qwen2.5-Coder-14B` |
| `agx-orin` (`192.168.1.128`) | Surgeon (Tier-2 Editor) | `Qwen2.5-32B` |

**Port assignments:**

- `ai-master:8090` — Raphael web runner (FastAPI/uvicorn)
- `orin-nano:8003` — AST mapper & contract verifier
- `z170n:8080` — Scout inference endpoint
- `agx-orin:8080` — Surgeon inference endpoint

---

## 3-Tier Execution Pipeline (5 Stages)

### Stage 1 — Map (`orin-nano`)

`mapper_client.build_repo_tarball()` packages the live working directory in memory (excluding `.git`, `venv`, `__pycache__`, and `*.log`) and streams it to `POST /map` on `orin-nano:8003`. The mapper returns a compact Markdown AST/Contract map plus structured line spans describing every function, class, and cross-file import.

### Stage 2 — Scout (`z170n`)

The Scout receives the compact map and the user's task description. It identifies only the **minimal target files and line ranges**, returning a structured response like:

```json
{"slices": [{"file": "web.py", "start_line": 10, "end_line": 45}]}
```

`mapper_client.slice_lines()` then extracts numbered code slices. When a target file is ≤ 140 lines, the full file is returned to preserve surrounding block context.

### Stage 3 — Surgeon (`agx-orin`)

The Surgeon receives the Contract Map and exact code slices. It generates verbatim `search` / `replace` hunks:

```json
{"summary": "Add GET /api/profiles endpoint", "edits": [...]}
```

A **1-shot automatic self-heal retry** fires if a search block fails to match on pass 1. The harness also caps consecutive tool parse/lint errors at **2 retries** before aborting.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

`verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using whitespace-tolerant span matching and automatic indentation alignment, then re-POSTs the patched tree to `orin-nano:8003/map`. The pipeline:

- **Rejects** any patch that introduces a `PYTHON_SYNTAX_ERROR`
- **Reports** any broken HTML/JS/FastAPI contracts
- Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Data Flow Summary

```
User Task
  → ai-master (orchestrator)
    → orin-nano:8003  [Stage 1: tarball → AST map]
    → z170n:8080      [Stage 2: Scout selects slices]
    → agx-orin:8080   [Stage 3: Surgeon generates hunks]
    → orin-nano:8003  [Stage 4: sandbox re-verification]
    → .pending_tools/  [staged diff JSON]
    → Web UI           [Stage 5: human approve/discard]
```

---

## Recent Enhancements

- **4-Zone KV Cache Architecture** — The orchestrator now manages a four-zone KV cache with thread lifecycle and context-aware `create_tool` gating, improving multi-turn editing sessions.
- **Tool Error Cap** — Consecutive tool parse/lint errors are capped at 2 retries to prevent runaway loops.
- **Wiki Guard Hardening** — Centralized path/Markdown linting with defensive tool JSON/Markdown parsing and error recovery, plus a max 4-column mobile table linter.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:23 PM EST.*
