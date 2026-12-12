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

`mapper_client.build_repo_tarball()` packages the live working directory **in memory** (excluding `.git`, `venv`, `__pycache__`, and `*.log`) and streams it to `POST /map` on `orin-nano:8003`. The mapper returns a compact Markdown **AST/Contract map** plus structured line spans describing every file's syntax tree and cross-file contracts.

### Stage 2 — Scout (`z170n`)

The Scout receives the compact map and the user's task description. Running `Qwen2.5-Coder-14B`, it identifies only the **minimal target files and line ranges**, returning a structured JSON response:

```json
{"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}
```

`mapper_client.slice_lines()` then extracts numbered code slices from the tarball. Files of 140 lines or fewer are returned in full to preserve surrounding block context.

### Stage 3 — Surgeon (`agx-orin`)

The Surgeon receives the Contract Map and exact code slices. Running `Qwen2.5-32B`, it generates verbatim `search` / `replace` hunks:

```json
{"summary": "...", "edits": [...]}
```

A **1-shot automatic self-heal retry** fires if a search block fails to match on the first pass, giving the model a second chance to produce a correct hunk without human intervention.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

`verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using **whitespace-tolerant span matching** and automatic indentation alignment, then re-POSTs the patched tree to `orin-nano:8003/map`.

- **Rejects** any patch that introduces a `PYTHON_SYNTAX_ERROR`
- **Reports** any broken HTML/JS/FastAPI contracts
- Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`

### Stage 5 — Human Approval Gate

Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Recent Hardening (from Git Commits)

| Commit | What Changed |
|--------|-------------|
| `3b90bcc` | Extracted 4-phase state machine (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) into harness |
| `dac8ccd` | 2-stage stall abort, ticket dedup, max-seq IDs, secret redaction in watchdog |
| `f29edaa` | Synced `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS` |
| `dfe0085` | Send deleted document paths during incremental `sync_rag` |
| `aafa184` | Include OtterWiki in `sync_rag` and sync Qdrant on every commit |

The **4-phase state machine** ensures every tool invocation passes through a deterministic lifecycle: the harness plans the action, validates it against policy, executes it, then updates internal state. The **2-stage stall abort** prevents runaway loops by detecting when a model stops producing output and escalating through two abort thresholds before killing the session. **Ticket dedup** and **max-seq IDs** ensure watchdog-generated tickets are never duplicated and always carry monotonically increasing sequence numbers. **Secret redaction** scrubs API keys and tokens from any logged output or ticket body.

The `TOOL SAFETY INVARIANT` sync guarantees that the list of tools allowed to mutate files on disk is always consistent with `harness_policy.MUTATING_TOOLS`, closing a gap where a new tool could accidentally bypass the approval gate.

---

## Data Flow Summary

1. **Tarball** → `ai-master` builds in-memory tarball, POSTs to `orin-nano:8003`
2. **AST Map** → `orin-nano` returns Markdown map + line spans
3. **Scout plan** → `z170n:8080` returns minimal file/line slices
4. **Code slices** → `mapper_client.slice_lines()` extracts from tarball
5. **Surgery** → `agx-orin:8080` generates search/replace hunks
6. **Sandbox verify** → `ai-master` applies hunks in `/tmp`, re-verifies via `orin-nano`
7. **Staged diff** → written to `.pending_tools/` as JSON
8. **Human gate** → user approves or discards via web UI on `ai-master:8090`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The mapper on `orin-nano` parses code into ASTs so the pipeline understands structure, not just raw text. This enables precise line-range targeting instead of blind regex edits. |
| **API** | Application Programming Interface | Each

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:53 AM EST.*
