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

- `ai-master:8090` — Raphael web UI & API (FastAPI/uvicorn)
- `orin-nano:8003` — AST mapper service (`POST /map`)
- `z170n:8080` — Scout LLM endpoint (`Qwen2.5-Coder-14B`)
- `agx-orin:8080` — Surgeon LLM endpoint (`Qwen2.5-32B`)

---

## The 5-Stage Pipeline in Plain English

### Stage 1 — Map (`orin-nano`)

`mapper_client.build_repo_tarball()` packages the live working directory **in memory** (excluding `.git`, `venv`, `__pycache__`, and `*.log`) and streams it to `POST /map` on `orin-nano:8003`. The mapper returns a compact Markdown AST/Contract map plus structured line spans — essentially a bird's-eye view of every file's syntax tree and cross-file dependencies.

### Stage 2 — Scout (`z170n`)

The compact map and the user's task description are sent to `z170n:8080`, which runs **Qwen2.5-Coder-14B**. The Scout acts as a tactician: it identifies only the **minimal target files and line ranges** needed for the edit, returning a structured JSON response like:

```json
{"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}
```

`mapper_client.slice_lines()` then extracts numbered code slices from the tarball. When a file is ≤ 140 lines, the full file is returned to preserve surrounding block context.

### Stage 3 — Surgeon (`agx-orin`)

The Contract Map and exact code slices are forwarded to `agx-orin:8080`, running **Qwen2.5-32B**. The Surgeon generates verbatim `search` / `replace` hunks:

```json
{"summary": "...", "edits": [...]}
```

A **1-shot automatic self-heal retry** fires if a search block fails to match on the first pass — the Surgeon gets one chance to re-examine the context and produce a corrected hunk.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

`verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using **whitespace-tolerant span matching** and automatic indentation alignment, then re-POSTs the patched tree to `orin-nano:8003/map`.

- **Rejects** any patch that introduces a `PYTHON_SYNTAX_ERROR`
- **Reports** any broken HTML/JS/FastAPI contracts
- Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are **only** updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Harness Hardening (Recent Commits)

| Commit | What Changed |
|--------|-------------|
| `3b90bcc` | 4-phase state machine extracted: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` |
| `dac8ccd` | 2-stage stall abort, ticket dedup, max-seq IDs, secret redaction in watchdog |
| `f29edaa` | `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS` |
| `dfe0085` | Deleted document paths sent during incremental `sync_rag` |
| `aafa184` | OtterWiki included in `sync_rag`; Qdrant synced on every commit |
| `c3af6f0` | `rag_search` kept inline when verified lessons match |

The **4-phase state machine** ensures every tool invocation passes through a deterministic lifecycle: the harness first plans the action, validates it against policy, executes it, and only then updates internal state. The **2-stage stall abort** prevents runaway loops by detecting when a tool call has stalled and escalating through two abort stages before killing the process. **Ticket dedup** and **max-seq IDs** prevent duplicate or out-of-order ticket creation, while **secret redaction** scrubs sensitive values from logs and ticket bodies.

The **TOOL SAFETY INVARIANT** sync with `harness_policy.MUTATING_TOOLS` is a critical guardrail: it ensures the harness only allows file-mutating tools that are explicitly whitelisted, preventing any LLM-generated tool call from accidentally modifying files outside the approved set.

---

## Data Flow Summary

1. **Tarball** → `ai-master` builds in-memory tarball → streams to `orin-nano:8003`
2. **AST Map** → `orin-nano` returns Markdown map + line spans → sent to `z170n:8080`
3. **Slices** → Scout returns minimal file/line targets → `mapper_client` extracts code
4. **Edits** → Slices + map sent to `agx-orin:8080` → Surgeon returns search/replace hunks
5. **Verify** → `ai-master` applies hunks in `/tmp/raphael_surgery_*` → re-maps on `orin-nano` → writes diff JSON to `.pending_tools/`
6. **Approve** → Human clicks Approve in web UI → files patched on disk → `reload_registry()`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:55 PM EST.*
