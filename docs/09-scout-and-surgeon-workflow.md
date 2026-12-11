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

- `ai-master:8090` — Raphael web runner (FastAPI/uvicorn)
- `orin-nano:8003` — AST mapper & contract verifier
- `z170n:8080` — Scout inference endpoint (`Qwen2.5-Coder-14B`)
- `agx-orin:8080` — Surgeon inference endpoint (`Qwen2.5-32B`)

---

## 5-Stage Execution Pipeline

### Stage 1 — Map (`orin-nano:8003`)

`mapper_client.build_repo_tarball()` packages the live working directory in memory (excluding `.git`, `venv`, `__pycache__`, and `*.log`) and streams it to `POST /map`. The `orin-nano` AST mapper returns a compact Markdown AST/Contract map plus structured line spans — a syntactic skeleton of the entire repository that downstream stages use to reason about code structure without ingesting every byte.

### Stage 2 — Scout (`z170n:8080`)

The Scout runs **Qwen2.5-Coder-14B**, a code-specialized model. It receives the compact map and the user's task description, then identifies only the **minimal target files and line ranges** needed for the edit. Its output is a structured JSON payload:

```json
{"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}
```

`mapper_client.slice_lines()` then extracts numbered code slices from the tarball. When a file is ≤ 140 lines, the full file is returned to preserve surrounding block context — a deliberate trade-off that gives the Surgeon enough context to avoid orphaned references.

### Stage 3 — Surgeon (`agx-orin:8080`)

The Surgeon runs **Qwen2.5-32B**, a larger general-purpose model. It receives the Contract Map and exact code slices, then generates verbatim `search` / `replace` hunks:

```json
{"summary": "...", "edits": [...]}
```

If a search block fails to match on the first pass, a **1-shot automatic self-heal retry** fires — the Surgeon re-examines the mismatched context and regenerates the hunk. This dramatically reduces manual re-submissions.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

`verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using whitespace-tolerant span matching and automatic indentation alignment, then re-POSTs the patched tree to `orin-nano:8003/map`. The system:

- **Rejects** any patch that introduces a `PYTHON_SYNTAX_ERROR`
- **Reports** any broken HTML/JS/FastAPI contracts
- Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## Harness State Machine & Safety

Recent refactoring extracted a **4-phase state machine** into the harness:

1. **PLAN** — Scout proposes edits
2. **VALIDATE** — Sandbox verification runs
3. **EXECUTE** — Patches are staged (not applied)
4. **UPDATE_STATE** — Registry reloads after approval

The `TOOL SAFETY INVARIANT` is now synced with `harness_policy.MUTATING_TOOLS`, ensuring that only explicitly whitelisted tools can trigger file mutations. The watchdog adds a **2-stage stall abort** with ticket deduplication, max-seq IDs, and secret redaction to prevent runaway loops or credential leakage in logs.

---

## Data Flow Summary

```
User Task → ai-master:8090 (web.py)
  → mapper_client builds tarball → POST orin-nano:8003/map
  → Scout (z170n:8080) selects slices
  → mapper_client.slice_lines() extracts code
  → Surgeon (agx-orin:8080) generates hunks
  → verify_and_diff_edits() sandboxes + re-verifies
  → Staged diff → Human approval → Apply + reload
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The mapper builds an AST/Contract map so the Scout and Surgeon reason about code structure (functions, classes, imports) rather than raw text — reducing hallucinated edits. |
| **API** | Application Programming Interface | All inter-node communication uses HTTP API endpoints (`POST /map`, `POST /api/approve-patch`). |
| **CLI** | Command-Line Interface | The pipeline is triggered via the web UI but the underlying modules are also callable from the command line. |
| **DNS** | Domain Name System | Hostnames like `ai-master` resolve to IPs via local DNS/hosts entries across the cluster. |
| **FastAPI** | FastAPI (web framework) | The web runner on `ai-master:8090` uses FastAPI + uvicorn to serve the approval UI and API endpoints. |
| **GPU** | Graphics Processing Unit | `ai-master` has no discrete GPU (`gpu_lines: []`); inference runs on `z170n` and `agx-orin` which have dedicated GPU hardware. |
| **HTTP** | HyperText Transfer Protocol | All node-to-node communication is HTTP-based (REST endpoints). |
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:52 AM EST.*
