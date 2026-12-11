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

- `ai-master:8090` — Raphael web UI (FastAPI/uvicorn)
- `orin-nano:8003` — AST mapper service (`POST /map`)
- `z170n:8080` — Scout LLM endpoint (`Qwen2.5-Coder-14B`)
- `agx-orin:8080` — Surgeon LLM endpoint (`Qwen2.5-32B`)

---

## The 5-Stage Pipeline

### Stage 1 — Map (`orin-nano`)

`mapper_client.build_repo_tarball()` packages the live working directory in memory, excluding `.git`, `venv`, `__pycache__`, and `*.log`, then streams it to `POST /map` on `orin-nano:8003`. The mapper returns a compact Markdown AST/Contract map plus structured line spans — a syntactic skeleton of the entire repository.

### Stage 2 — Scout (`z170n`)

The Scout receives the compact map and the user's task description. Running `Qwen2.5-Coder-14B`, it identifies only the **minimal target files and line ranges** needed for the edit, returning a structured response like:

```json
{"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}
```

`mapper_client.slice_lines()` then extracts numbered code slices from the tarball. When a file is ≤ 140 lines, the full file is returned to preserve surrounding block context.

### Stage 3 — Surgeon (`agx-orin`)

The Surgeon receives the Contract Map and exact code slices. Running `Qwen2.5-32B`, it generates verbatim `search` / `replace` hunks:

```json
{"summary": "...", "edits": [...]}
```

A **1-shot automatic self-heal retry** fires if a search block fails to match on the first pass, giving the Surgeon a second chance to produce a correct hunk.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

`verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using whitespace-tolerant span matching and automatic indentation alignment, then re-POSTs the patched tree to `orin-nano:8003/map`.

- **Rejects** any patch that introduces a `PYTHON_SYNTAX_ERROR`
- **Reports** any broken HTML/JS/FastAPI contracts
- Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`

### Stage 5 — Human Approval Gate

Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Harness Hardening (Recent Commits)

| Commit | What Changed |
|--------|-------------|
| `3b90bcc` | Extracted 4-phase state machine (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) into harness |
| `dac8ccd` | 2-stage stall abort, ticket dedup, max-seq IDs, secret redaction in watchdog |
| `f29edaa` | Synced `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS` |
| `dfe0085` | Send deleted document paths during incremental `sync_rag` |
| `aafa184` | Include OtterWiki in `sync_rag` and sync Qdrant on every commit |

The state machine ensures every tool invocation passes through four deterministic phases before execution, preventing runaway mutations. The watchdog's 2-stage stall abort detects hung LLM calls and kills them before they block the pipeline, while ticket deduplication prevents duplicate alerts from firing on repeated failures.

---

## Data Flow Summary

1. **Tarball** → `ai-master` builds in memory → streams to `orin-nano:8003`
2. **AST Map** → `orin-nano` returns Markdown + line spans → `z170n:8080`
3. **Slices** → `z170n` returns minimal file/line targets → extracted by `mapper_client`
4. **Edits** → `agx-orin:8080` generates search/replace hunks → sandbox-verified on `ai-master`
5. **Diff** → written to `.pending_tools/` → rendered in web UI → human approves → files updated

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The mapper on `orin-nano` parses code into ASTs so the pipeline understands structure (functions, classes, imports) rather than raw text — enabling precise, context-aware edits |
| **LLM** | Large Language Model | Both Scout (`Qwen2.5-Coder-14B`) and Surgeon (`Qwen2.5-32B`) are LLMs specialized for code generation and editing |
| **API** | Application Programming Interface | All inter-node communication uses HTTP APIs (`POST /map`, `POST /api/approve-patch`) |
| **UI** | User Interface | The web UI on `ai-master:8090` is the human approval gate — no edit lands without it |
| **IaC** | Infrastructure as Code | `homelab-iac` is one of the repositories the pipeline can edit; Ansible playbooks like `ai-master.yml` are IaC |
| **KV-cache** | Key-Value Cache | LLM inference on

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:21 AM EST.*
