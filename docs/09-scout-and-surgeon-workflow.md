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

- `ai-master:8090` — Raphael web UI & API (FastAPI + uvicorn)
- `orin-nano:8003` — AST mapper service (`POST /map`)
- `z170n:8080` — Scout LLM inference (`Qwen2.5-Coder-14B`)
- `agx-orin:8080` — Surgeon LLM inference (`Qwen2.5-32B`)

---

## The 5-Stage Pipeline in Plain English

### Stage 1 — Map (`orin-nano`)

`mapper_client.build_repo_tarball()` packages the live working directory **in memory** (excluding `.git`, `venv`, `__pycache__`, and `*.log`) and streams it to `POST /map` on `orin-nano:8003`. The mapper returns a compact Markdown **AST/Contract map** plus structured line spans — a bird's-eye view of every file's syntax tree and cross-file dependencies.

### Stage 2 — Scout (`z170n`)

The compact map and user task are sent to `z170n:8080`, which runs **Qwen2.5-Coder-14B**. The Scout identifies only the **minimal target files and line ranges** needed for the edit, returning structured JSON like:

```json
{"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}
```

`mapper_client.slice_lines()` then extracts numbered code slices. When a file is ≤ 140 lines, the full file is returned to preserve surrounding block context.

### Stage 3 — Surgeon (`agx-orin`)

The Contract Map and exact code slices are sent to `agx-orin:8080`, running **Qwen2.5-32B**. The Surgeon generates verbatim `search` / `replace` hunks:

```json
{"summary": "...", "edits": [...]}
```

A **1-shot automatic self-heal retry** fires if a search block fails to match on the first pass — the Surgeon re-examines the context and re-attempts the edit.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

`verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using **whitespace-tolerant span matching** and automatic indentation alignment, then re-POSTs the patched tree to `orin-nano:8003/map`. The system:

- **Rejects** any patch that introduces a `PYTHON_SYNTAX_ERROR`
- **Reports** any broken HTML/JS/FastAPI contracts
- **Writes** verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Recent Hardening (from Git Commits)

| Commit | What Changed |
|--------|-------------|
| `3b90bcc` | Extracted 4-phase state machine (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) into the harness |
| `dac8ccd` | 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction in the watchdog |
| `f29edaa` | Synced `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS` |
| `aafa184` | Included OtterWiki in `sync_rag` and synced Qdrant on every commit |
| `dfe0085` | Send deleted document paths during incremental `sync_rag` |

The **4-phase state machine** ensures every tool invocation follows a strict lifecycle: the harness plans the action, validates it against the safety policy, executes it, and then updates internal state — preventing runaway loops or unauthorized mutations.

The **2-stage stall abort** in the watchdog detects when a pipeline stage hangs, aborts it, files a deduplicated ticket, and redacts any secrets that may have leaked into logs.

---

## Data Flow Summary

1. **Tarball** → `ai-master` builds, `orin-nano` parses into AST map
2. **Map + task** → `z170n` Scout selects minimal slices
3. **Slices + map** → `agx-orin` Surgeon generates search/replace hunks
4. **Hunks** → `ai-master` sandbox-applies, `orin-nano` re-verifies syntax/contracts
5. **Diff** → Human approves via web UI → files written to disk → hot-reload

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The mapper on `orin-nano` builds ASTs so the Scout and Surgeon understand code structure, not just raw text — enabling precise, syntax-aware edits |
| **LLM** | Large Language Model | Both the Scout (`Qwen2.5-Coder-14B`) and Surgeon (`Qwen2.5-32B`) are LLMs running on dedicated nodes |
| **API** | Application Programming Interface | All inter-node communication uses HTTP APIs (`POST /map`, `POST /api/approve-patch`) |
| **UI** | User Interface | The web UI on `ai-master:8090` is the human approval gate |
| **JSON** | JavaScript Object Notation | Structured data format

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:25 PM EST.*
