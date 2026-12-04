# Scout & Surgeon AST Code-Editing Workflow

## Overview
The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) allows Raphael to safely edit multi-file codebases (`~/lab-runner`, `~/homelab-iac`, and future edge/microcontroller repositories) across the 3-tier homelab cluster with deterministic syntax and cross-file contract verification before any file is modified on disk.

## 3-Tier Execution Pipeline
1. **Stage 1 — Map (`orin-nano`, `192.168.1.116:8003`):**
   - `mapper_client.build_repo_tarball()` packages the live working directory in memory (excluding `.git`, `venv`, `__pycache__`, and `*.log`) and streams it to `POST /map`.
   - `orin-nano` returns the compact Markdown AST/Contract map plus structured line spans.
2. **Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — `Qwen2.5-Coder-14B`):**
   - Receives the compact map and user task.
   - Identifies only the minimal target files and line ranges (`{"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}`).
   - `mapper_client.slice_lines()` extracts numbered code slices (returning full files when <= 140 lines to preserve surrounding block context).
3. **Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — `Qwen2.5-32B`):**
   - Receives the Contract Map and exact code slices.
   - Generates verbatim `search` / `replace` hunks (`{"summary": "...", "edits": [...]}`).
   - Includes a 1-shot automatic self-heal retry if a search block fails to match on pass 1.
4. **Stage 4 — Sandbox Verification & Staging (`ai-master` -> `orin-nano`):**
   - `verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using whitespace-tolerant span matching and automatic indentation alignment, and re-POSTs the patched tree to `orin-nano:8003/map`.
   - Rejects any patch that introduces a `PYTHON_SYNTAX_ERROR` and reports any broken HTML/JS/FastAPI contracts.
   - Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.
5. **Stage 5 — Human Approval Gate (`web.py` + `static/app.js`):**
   - Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`).
   - Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.
