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

| Node | Role in Pipeline |
|------|------------------|
| `ai-master` (`192.168.1.102`) | Orchestrator, web UI, sandbox verification |
| `orin-nano` (`192.168.1.116`) | AST mapper & contract verifier |
| `z170n` (`192.168.1.103`) | Scout (Tier-1 Tactician) |
| `agx-orin` (`192.168.1.128`) | Surgeon (Tier-2 Editor) |

**Port assignments:**

- `ai-master:8090` — Raphael web UI (FastAPI + uvicorn)
- `orin-nano:8003` — AST mapper service (`POST /map`)
- `z170n:8080` — Scout LLM endpoint (`Qwen2.5-Coder-14B`)
- `agx-orin:8080` — Surgeon LLM endpoint (`Qwen2.5-32B`)

---

## The 5-Stage Pipeline

### Stage 1 — Map (`orin-nano:8003`)

`mapper_client.build_repo_tarball()` packages the live working directory in memory (excluding `.git`, `venv`, `__pycache__`, and `*.log`) and streams it to `POST /map`. The mapper returns a compact Markdown AST/Contract map plus structured line spans. This gives the downstream stages a structural understanding of the codebase without sending every byte to the LLMs.

### Stage 2 — Scout (`z170n:8080` — `Qwen2.5-Coder-14B`)

The Scout receives the compact map and the user's task description. It identifies only the **minimal target files and line ranges**, returning a structured response like:

```json
{"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}
```

`mapper_client.slice_lines()` then extracts numbered code slices. When a file is ≤ 140 lines, the full file is returned to preserve surrounding block context.

### Stage 3 — Surgeon (`agx-orin:8080` — `Qwen2.5-32B`)

The Surgeon receives the Contract Map and exact code slices. It generates verbatim `search` / `replace` hunks:

```json
{"summary": "...", "edits": [...]}
```

A **1-shot automatic self-heal retry** fires if a search block fails to match on pass 1, giving the pipeline resilience against minor whitespace or indentation drift.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

`verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using whitespace-tolerant span matching and automatic indentation alignment, and re-POSTs the patched tree to `orin-nano:8003/map`. The pipeline:

- **Rejects** any patch that introduces a `PYTHON_SYNTAX_ERROR`
- **Reports** any broken HTML/JS/FastAPI contracts
- Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Harness Hardening (Recent Commits)

| Commit | What Changed |
|--------|-------------|
| `3b90bcc` | Extracted 4-phase state machine: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` |
| `dac8ccd` | 2-stage stall abort, ticket dedup, max-seq IDs, secret redaction |
| `f29edaa` | Synced `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS` |

The 4-phase state machine ensures every tool invocation passes through explicit planning and validation before execution, preventing runaway mutations. The watchdog's 2-stage stall abort detects hung LLM calls and kills them before they block the pipeline, while ticket deduplication prevents duplicate issue creation. Secret redaction ensures no API keys or tokens leak into logs or ticket bodies.

---

## Data Flow Summary

1. **Tarball** → `orin-nano` (AST map)
2. **Map + task** → `z170n` (Scout identifies slices)
3. **Slices + map** → `agx-orin` (Surgeon generates edits)
4. **Edits** → `ai-master` sandbox → re-verify on `orin-nano`
5. **Diff** → human approval → apply + hot-reload

Each stage is stateless and idempotent. The pipeline can be re-run from any stage if an intermediate result is rejected.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The mapper builds an AST/Contract map so LLMs understand code structure (functions, classes, imports) without parsing raw text themselves. |
| **LLM** | Large Language Model | The Scout and Surgeon are both LLMs — specialized models fine-tuned for code generation and editing tasks. |
| **API** | Application Programming Interface | All inter-node communication uses HTTP APIs (`POST /map`, `POST /api/approve-patch`). |
| **UI** | User Interface | The web UI (Stage 5) is the human-in-the-loop gate — no code changes without visual approval. |
| **SDK** | Software Development Kit | Not directly used, but the pipeline's modular design means new LLM backends can be swapped via SDK-style client wrappers. |
| **JSON** | JavaScript Object Notation | The structured format for all pipeline messages (slices, edits, diffs). |
| **HTTP** | HyperText Transfer Protocol | The transport layer for all inter-service calls across the cluster. |
| **VM** | Virtual Machine | Not used here — all nodes run bare-metal or containerized, keeping latency low for LLM inference. |
| **CI** | Continuous Integration

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:37 AM EST.*
