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
- `z170n:8080` — Scout LLM inference (`Qwen2.5-Coder-14B`)
- `agx-orin:8080` — Surgeon LLM inference (`Qwen2.5-32B`)

---

## The 5-Stage Pipeline in Detail

### Stage 1 — Map (`orin-nano`)

`mapper_client.build_repo_tarball()` packages the live working directory in memory, excluding `.git`, `venv`, `__pycache__`, and `*.log`, then streams it to `POST /map` on `orin-nano:8003`. The mapper returns a compact Markdown AST/Contract map plus structured line spans — a structural blueprint of the entire repository without sending raw source to the LLMs.

### Stage 2 — Scout (`z170n`)

The Scout receives the compact map and the user's task description. Running `Qwen2.5-Coder-14B`, it identifies only the **minimal target files and line ranges**, returning a structured response like:

```json
{"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}
```

`mapper_client.slice_lines()` then extracts numbered code slices from the tarball. When a file is ≤ 140 lines, the full file is returned to preserve surrounding block context.

### Stage 3 — Surgeon (`agx-orin`)

The Surgeon receives the Contract Map and exact code slices. Running `Qwen2.5-32B`, it generates verbatim `search` / `replace` hunks:

```json
{"summary": "...", "edits": [...]}
```

A **1-shot automatic self-heal retry** fires if a search block fails to match on the first pass, giving the Surgeon a second chance to produce a correct hunk without human intervention.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

`verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using whitespace-tolerant span matching and automatic indentation alignment, then re-POSTs the patched tree to `orin-nano:8003/map`. This catches:

- **`PYTHON_SYNTAX_ERROR`** — any patch that breaks Python syntax is rejected outright
- **Broken HTML/JS/FastAPI contracts** — cross-file contract violations are reported

Verified unified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` for human review.

### Stage 5 — Human Approval Gate

Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading so the running system picks up changes immediately.

---

## Recent Hardening (Git Commits)

| Commit | What Changed |
|--------|-------------|
| `3b90bcc` | Extracted 4-phase state machine (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) into harness |
| `dac8ccd` | 2-stage stall abort, ticket dedup, max-seq IDs, secret redaction in watchdog |
| `f29edaa` | Synced `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS` |
| `dfe0085` | Send deleted document paths during incremental `sync_rag` |
| `aafa184` | Include OtterWiki in `sync_rag` and sync Qdrant on every commit |

The state machine extraction is the most architecturally significant change: the harness now enforces a strict four-phase lifecycle for every tool invocation, preventing the agent from jumping directly to file mutations without first planning and validating. The `TOOL SAFETY INVARIANT` sync ensures that the list of mutating tools in the prompt matches the authoritative `harness_policy.MUTATING_TOOLS` set — closing a gap where the agent could theoretically invoke a file-write tool without the safety gate.

---

## Data Flow Summary

1. **Tarball** → `ai-master` builds in-memory, streams to `orin-nano`
2. **AST Map** → `orin-nano` returns structural blueprint to `ai-master`
3. **Slices** → `ai-master` extracts minimal code ranges, sends to `z170n` (Scout)
4. **Edits** → `z170n` returns target slices; `ai-master` forwards to `agx-orin` (Surgeon)
5. **Hunks** → `agx-orin` returns search/replace pairs; `ai-master` applies in `/tmp` sandbox
6. **Re-verify** → patched tree re-POSTed to `orin-nano` for syntax/contract check
7. **Diff** → verified diff staged in `.pending_tools/` as JSON
8. **Approval** → human clicks Approve in web UI; files written, registry hot-reloaded

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition | Why It Matters Here |
|------|-----------|-------------------|
| **AST** | Abstract Syntax Tree — a tree representation of code's structural grammar | The mapper parses repos into ASTs so LLMs reason about structure, not raw text |
| **LLM** | Large Language Model — a neural network trained on code/text for generation tasks | Scout and Surgeon are both LLMs serving different pipeline roles |
| **API** | Application Programming Interface — a defined way for software components to communicate | Each

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:43 PM EST.*
