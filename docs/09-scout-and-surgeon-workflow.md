# Scout & Surgeon AST Code-Editing Workflow

## Overview

The **Scout & Surgeon** pipeline lets Raphael safely edit multi-file codebases (`~/lab-runner`, `~/homelab-iac`, and future edge/microcontroller repositories) across the homelab cluster. No file is ever touched on disk until a human explicitly approves the staged diff through the web UI. Two Python modules implement the entire pipeline:

| Module | Location | Role |
|--------|----------|------|
| `scout_and_surgery.py` | `~/lab-runner/tools/` | Orchestrates the full 5-stage pipeline |
| `mapper_client.py` | `~/lab-runner/tools/` | Builds tarballs, extracts code slices, posts to AST mapper |

These modules run inside the `lab-runner` Python virtual environment on **ai-master**, provisioned by the Ansible playbook `ai-master.yml`. That playbook installs core dependencies (`openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs`) into `~/lab-runner/.venv` and deploys a user-level systemd unit (`raphael.service`) that keeps the web runner alive on port **8090**.

---

## Cluster Nodes & Ports

| Node | Role in Pipeline |
|------|------------------|
| `ai-master` (`192.168.1.102`) | Orchestrator, web UI, sandbox verification |
| `orin-nano` (`192.168.1.116`) | AST mapper & contract verifier |
| `z170n` (`192.168.1.103`) | Scout (Tier-1 Tactician) |
| `agx-orin` (`192.168.1.128`) | Surgeon (Tier-2 Editor) |

**Port assignments:**

- `ai-master:8090` — Raphael web runner (FastAPI/uvicorn)
- `orin-nano:8003` — AST mapper & contract verifier
- `z170n:8080` — Scout inference endpoint (`Qwen2.5-Coder-14B`)
- `agx-orin:8080` — Surgeon inference endpoint (`Qwen2.5-32B`)

---

## 3-Tier Execution Pipeline

### Stage 1 — Map (`orin-nano:8003`)

`mapper_client.build_repo_tarball()` packages the live working directory in memory (excluding `.git`, `venv`, `__pycache__`, and `*.log`) and streams it to `POST /map`. The mapper returns a compact Markdown AST/Contract map plus structured line spans.

### Stage 2 — Scout (`z170n:8080`)

The Scout receives the compact map and user task. It identifies only the minimal target files and line ranges (e.g., `{"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}`). Then `mapper_client.slice_lines()` extracts numbered code slices — returning full files when ≤ 140 lines to preserve surrounding block context.

### Stage 3 — Surgeon (`agx-orin:8080`)

The Surgeon receives the Contract Map and exact code slices. It generates verbatim `search` / `replace` hunks (`{"summary": "...", "edits": [...]}`). A 1-shot automatic self-heal retry fires if a search block fails to match on pass 1.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

`verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using whitespace-tolerant span matching and automatic indentation alignment, and re-POSTs the patched tree to `orin-nano:8003/map`. It rejects any patch that introduces a `PYTHON_SYNTAX_ERROR` and reports broken HTML/JS/FastAPI contracts. Verified unified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Error Handling & Resilience

- **Tool parse/lint errors** are capped at 2 consecutive retries before the harness aborts (commit `44e802c`).
- **Surgeon self-heal**: if a `search` block fails to match, the pipeline automatically retries once with adjusted context.
- **Syntax gate**: any patch introducing a `PYTHON_SYNTAX_ERROR` is rejected outright before staging.

---

## Data Flow Summary

```
User Task
  → mapper_client builds tarball → POST /map (orin-nano:8003)
  → Compact AST map returned
  → Scout (z170n:8080) selects minimal slices
  → slice_lines() extracts code
  → Surgeon (agx-orin:8080) generates search/replace hunks
  → verify_and_diff_edits() sandbox-applies on ai-master
  → Re-POST patched tree to orin-nano for contract check
  → Unified diff staged in .pending_tools/
  → Human approves via web UI (port 8090)
  → Files written, registry hot-reloaded
```

---

## Deployment Details

- **Systemd unit**: `raphael.service` (user-level) on `ai-master` keeps uvicorn alive on port 8090.
- **Ansible playbook**: `ai-master.yml` provisions the venv, installs dependencies, and deploys the systemd unit.
- **Pending patches**: stored as JSON in `~/lab-runner/.pending_tools/` with repo name and timestamp for traceability.
- **Temporary sandboxes**: created under `/tmp/raphael_surgery_*` and cleaned up after verification.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:05 PM EST.*
