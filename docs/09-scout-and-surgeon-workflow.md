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

## 5-Stage Execution Pipeline

### Stage 1 — Map (`orin-nano:8003`)

`mapper_client.build_repo_tarball()` packages the live working directory in memory (excluding `.git`, `venv`, `__pycache__`, and `*.log`) and streams it to `POST /map`. The `orin-nano` mapper returns a compact Markdown AST/Contract map plus structured line spans, giving the pipeline a structural understanding of every file without sending raw source to the LLM tiers.

### Stage 2 — Scout (`z170n:8080`)

The Scout (running `Qwen2.5-Coder-14B`) receives the compact map and the user's task description. It identifies only the **minimal target files and line ranges**, returning a structured response like:

```json
{"slices": [{"file": "web.py", "start_line": 10, "end_line": 45}]}
```

`mapper_client.slice_lines()` then extracts numbered code slices from the tarball. When a file is ≤ 140 lines, the full file is returned to preserve surrounding block context.

### Stage 3 — Surgeon (`agx-orin:8080`)

The Surgeon (running `Qwen2.5-32B`) receives the Contract Map and exact code slices. It generates verbatim `search` / `replace` hunks:

```json
{"summary": "Add GET /api/profiles endpoint", "edits": [...]}
```

A **1-shot automatic self-heal retry** fires if a search block fails to match on pass 1, giving the Surgeon a second chance to produce a valid hunk.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

`verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using **whitespace-tolerant span matching** and automatic indentation alignment, then re-POSTs the patched tree to `orin-nano:8003/map`. The pipeline:

- **Rejects** any patch that introduces a `PYTHON_SYNTAX_ERROR`
- **Reports** any broken HTML/JS/FastAPI contracts
- Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Recent Hardening & Safety Additions

Recent commits have tightened the pipeline in several ways:

- **`reset_sandbox` tool** — A verified tool for immutable overlayroot reset, now gated behind the mutating-tools confirmation flow. It passes `homelab-iac` `inventory.ini` and verifies boot timestamp changes to confirm the sandbox actually reset.
- **Fence/think stripping** — `create_tool` now hardens against stray fence markers and `think` tokens in LLM output, with automatic syntax retry on malformed results.
- **Background hang-watchdog** — A 180-second watchdog is wired into task heartbeats and the ticket engine, ensuring stalled pipeline runs are detected and surfaced rather than silently hanging.
- **Node rename** — `pi4-worker-01` has been renamed to `worker-01` across telemetry metadata, triage logic, and Ansible inventory.

---

## Data Flow Summary

```
User task → ai-master:8090 (web.py)
  → Stage 1: tarball → orin-nano:8003 /map → AST map
  → Stage 2: AST map → z170n:8080 → minimal slices
  → Stage 3: slices → agx-orin:8080 → search/replace hunks
  → Stage 4: hunks applied in /tmp sandbox → re-verified on orin-nano:8003
  → Stage 5: diff rendered in UI → human approves → files written → hot-reload
```

Every stage is deterministic and auditable. The pipeline never uses raw `sed`/`awk` or unstructured string replacement — all edits flow through structured AST-level patches with checksums, ensuring consistency between the map representation and the applied patch.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:29 AM EST.*
