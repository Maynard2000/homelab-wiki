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
- `z170n:8080` — Scout LLM endpoint (`Qwen2.5-Coder-14B`)
- `agx-orin:8080` — Surgeon LLM endpoint (`Qwen2.5-32B`)

---

## The 5-Stage Pipeline in Detail

### Stage 1 — Map (`orin-nano`)

`mapper_client.build_repo_tarball()` packages the live working directory **in memory** (excluding `.git`, `venv`, `__pycache__`, and `*.log`) and streams it to `POST /map` on `orin-nano:8003`. The mapper returns a compact Markdown **AST/Contract map** plus structured line spans — a structural summary of every file's syntax tree and cross-file API contracts.

### Stage 2 — Scout (`z170n`)

The Scout receives the compact map and the user's task description. Running `Qwen2.5-Coder-14B`, it identifies only the **minimal target files and line ranges** needed for the edit:

```json
{"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}
```

`mapper_client.slice_lines()` then extracts numbered code slices from the tarball. When a file is ≤ 140 lines, the full file is returned to preserve surrounding block context.

### Stage 3 — Surgeon (`agx-orin`)

The Surgeon receives the Contract Map and exact code slices. Running `Qwen2.5-32B`, it generates verbatim `search` / `replace` hunks:

```json
{"summary": "...", "edits": [...]}
```

A **1-shot automatic self-heal retry** fires if a search block fails to match on the first pass — the Surgeon re-examines the context and re-attempts the hunk.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

`verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using **whitespace-tolerant span matching** and automatic indentation alignment, then re-POSTs the patched tree to `orin-nano:8003/map`.

- **Rejects** any patch that introduces a `PYTHON_SYNTAX_ERROR`
- **Reports** any broken HTML/JS/FastAPI contracts
- Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`

### Stage 5 — Human Approval Gate

Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Harness Hardening (Recent Commits)

| Commit | What Changed |
|--------|-------------|
| `3b90bcc` | 4-phase state machine extracted (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) |
| `dac8ccd` | 2-stage stall abort, ticket dedup, max-seq IDs, secret redaction |
| `f29edaa` | `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS` |

The state machine ensures every pipeline invocation follows a deterministic lifecycle. The watchdog's 2-stage stall abort prevents runaway LLM loops, while ticket deduplication and secret redaction keep the ticketing system clean and safe. The tool safety invariant guarantees that only explicitly whitelisted mutating tools can touch the filesystem.

---

## Data Flow Summary

1. **Tarball** → `ai-master` builds, `orin-nano` parses into AST map
2. **Map + task** → `z170n` Scout selects minimal slices
3. **Slices + contracts** → `agx-orin` Surgeon generates search/replace hunks
4. **Hunks** → `ai-master` sandbox-applies, `orin-nano` re-verifies syntax
5. **Diff** → human approves via web UI → files written to disk

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|------|---------|---------------------|
| **AST** | Abstract Syntax Tree | The structural representation of source code; the mapper builds AST maps so the Scout can reason about code structure without reading every line |
| **API** | Application Programming Interface | The HTTP endpoints (`POST /map`, `POST /api/approve-patch`) that wire the pipeline stages together |
| **CLI** | Command-Line Interface | Not used here — all interaction is via the web UI to enforce the approval gate |
| **DDR4** | Double Data Rate 4 SDRAM | `ai-master` has 16 GB DDR4-2666; sufficient for the orchestrator role |
| **FastAPI** | A modern Python web framework | Powers the Raphael web UI on port 8090 and the AST mapper on `orin-nano` |
| **GPU** | Graphics Processing Unit | `ai-master` has no GPU; inference is offloaded to `z170n` and `agx-orin` |
| **HTTP** | HyperText Transfer Protocol | The transport layer for all inter-node communication |
| **IaC** | Infrastructure as Code | `homelab-iac` is one of the repositories the pipeline can edit |
| **JSON** | JavaScript Object Notation | The structured format for slices, edits, and pending patches |
| **LLM** | Large Language Model | `Qwen2.5-Coder-

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:33 PM EST.*
