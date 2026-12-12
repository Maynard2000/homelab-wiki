# Scout & Surgeon AST Code-Editing Workflow

## Overview

The **Scout & Surgeon** pipeline lets Raphael safely edit multi-file codebases (`~/lab-runner`, `~/homelab-iac`, and future edge/microcontroller repositories) across the 3-tier homelab cluster. No file is ever touched on disk until a human explicitly approves the staged diff through the web UI. Two Python modules implement the entire pipeline:

| Module | Location | Role |
|--------|----------|------|
| `scout_and_surgery.py` | `~/lab-runner/tools/` | Orchestrates the full 5-stage pipeline |
| `mapper_client.py` | `~/lab-runner/tools/` | Builds tarballs, extracts code slices, posts to AST mapper |

These modules run inside the `lab-runner` Python virtual environment on **ai-master**, provisioned by the Ansible playbook `ai-master.yml`. That playbook installs core dependencies (`openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs`) into `~/lab-runner/.venv` and deploys a user-level systemd unit (`raphael.service`) that keeps the web runner alive on port **8090**.

Recent commits have hardened the pipeline significantly: a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) was extracted into the harness, a 2-stage stall abort with ticket deduplication and secret redaction was added to the watchdog, and the `TOOL SAFETY INVARIANT` was synced with `harness_policy.MUTATING_TOOLS` to prevent unauthorized file mutations.

---

## Cluster Nodes & Ports

| Node (`IP`) | Role |
|-------------|------|
| `ai-master` (`192.168.1.102`) | Orchestrator, web UI, sandbox verification |
| `orin-nano` (`192.168.1.116`) | AST mapper & contract verifier |
| `z170n` (`192.168.1.103`) | Scout (Tier-1 Tactician) |
| `agx-orin` (`192.168.1.128`) | Surgeon (Tier-2 Editor) |

**Port assignments:**

- `ai-master:8090` — Raphael web UI & API (FastAPI + Uvicorn)
- `orin-nano:8003` — AST mapper service (`POST /map`)
- `z170n:8080` — Scout LLM inference (`Qwen2.5-Coder-14B`)
- `agx-orin:8080` — Surgeon LLM inference (`Qwen2.5-32B`)

---

## The 5-Stage Pipeline in Detail

### Stage 1 — Map (`orin-nano`)

`mapper_client.build_repo_tarball()` packages the live working directory in memory, excluding `.git`, `venv`, `__pycache__`, and `*.log`, then streams it to `POST /map` on `orin-nano:8003`. The mapper returns a compact Markdown AST/Contract map plus structured line spans — a structural blueprint of the entire repository without sending raw source to the LLMs.

### Stage 2 — Scout (`z170n`)

The Scout receives the compact map and the user's task description. Running `Qwen2.5-Coder-14B`, it identifies only the **minimal target files and line ranges**, returning a structured JSON response like:

```json
{"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}
```

`mapper_client.slice_lines()` then extracts numbered code slices from those ranges. When a file is ≤ 140 lines, the full file is returned to preserve surrounding block context — a deliberate design choice to avoid the Surgeon losing track of function boundaries.

### Stage 3 — Surgeon (`agx-orin`)

The Surgeon receives the Contract Map and exact code slices. Running `Qwen2.5-32B`, it generates verbatim `search` / `replace` hunks:

```json
{"summary": "...", "edits": [...]}
```

A **1-shot automatic self-heal retry** is built in: if a search block fails to match on pass 1, the Surgeon gets one additional attempt to produce a corrected hunk before the pipeline aborts.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

`verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using whitespace-tolerant span matching and automatic indentation alignment, then re-POSTs the patched tree to `orin-nano:8003/map`.

- **Rejects** any patch that introduces a `PYTHON_SYNTAX_ERROR`
- **Reports** any broken HTML/JS/FastAPI contracts
- Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Recent Hardening Changes

Recent commits have tightened the pipeline's safety and reliability:

- **4-Phase State Machine** (`3b90bcc`): The harness now runs through `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, making each phase's entry and exit conditions explicit and auditable.
- **2-Stage Stall Abort** (`dac8ccd`): The watchdog detects hung LLM calls and aborts after two consecutive stalls. Ticket deduplication prevents duplicate alerts, and secret redaction ensures no credentials leak into logs or tickets.
- **Tool Safety Invariant** (`f29edaa`): The `TOOL SAFETY INVARIANT` prompt is now synced with `harness_policy.MUTATING_TOOLS`, ensuring the LLM cannot invoke file-mutating tools outside the approved pipeline.
- **RAG Sync** (`aafa184`, `dfe0085`): `sync_rag` now includes OtterWiki and sends deleted document paths during incremental syncs, keeping the retrieval index consistent with the live repository.

---

## Data Flow Summary

1. **Tarball** → `orin-nano` (AST map)
2. **Map + task** → `z170n` (Scout identifies slices)
3. **Slices + map** → `agx-orin` (Surgeon generates hunks)
4. **Hunks** → `ai-master` sandbox (verify, diff, stage)
5. **Diff** → Human (approve or discard via web UI)

Each stage is stateless and idempotent — the pipeline can be re-run from any stage without side effects on the live repository.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The mapper builds an AST/Contract map so LLMs reason about code structure, not raw text — reducing hallucinated edits. |
| **LLM** | Large Language Model | The Scout (`Qwen2.5-Coder-14B`) and Surgeon (`Qwen2.5-32B`) are specialized LLMs for code tasks. |
| **API** | Application Programming Interface | All inter-node communication uses HTTP APIs (`POST /map`, `POST /api/approve-patch`). |
| **UI** | User Interface | The web UI (Stage 5) is the human approval gate — no edits apply without it. |
| **JSON** | JavaScript Object Notation | Structured data format for slices, hunks, and patch files exchanged between stages. |
| **IaC** | Infrastructure as Code | `homelab-iac` is one of the target

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:40 PM EST.*
