# Scout & Surgeon AST Code-Editing Workflow

## Overview

The **Scout & Surgeon** pipeline is Raphael's multi-file code-editing system. It enables safe, deterministic edits across repositories (`~/lab-runner`, `~/homelab-iac`, and future edge/microcontroller repos) by distributing work across three GPU-equipped nodes in the homelab cluster. No file is ever modified on disk until a human explicitly approves the staged diff through the web UI.

The pipeline lives in two Python modules:

| Module | Location | Role |
|--------|----------|------|
| `scout_and_surgery.py` | `~/lab-runner/tools/` | Orchestrates the full 5-stage pipeline |
| `mapper_client.py` | `~/lab-runner/tools/` | Builds tarballs, extracts code slices, posts to the mapper |

---

## Architecture at a Glance

```
┌─────────────┐    tarball     ┌──────────────┐   AST map    ┌─────────────┐
│  ai-master   │───POST /map──▶│  orin-nano    │───Markdown──▶│   z170n     │
│  (orchestr.) │               │  :8003        │   + spans    │  :8080 (14B)│
└──────┬──────┘               └──────────────┘              └──────┬──────┘
       │                                                            │
       │  slices + map                                             │ slices
       │                                                          ▼
       │                                               ┌─────────────────┐
       │                                               │    agx-orin     │
       │                                               │  :8080 (32B)    │
       │                                               └────────┬────────┘
       │                                                        │ edits
       ▼                                                        ▼
  verify & stage  ◀─────────────────────────────────────────────┘
       │
       ▼
  Human Approval Gate (web UI)
```

---

## Cluster Nodes & Ports

| Node | IP | Role | Port | Model / Service |
|------|----|------|------|-----------------|
| `ai-master` | `192.168.1.102` | Orchestrator & web UI | `8090` | Raphael web runner (uvicorn) |
| `orin-nano` | `192.168.1.116` | AST mapper & verifier | `8003` | Code parser / contract checker |
| `z170n` | `192.168.1.103` | Scout (Tier-1 Tactician) | `8080` | `Qwen2.5-Coder-14B` |
| `agx-orin` | `192.168.1.128` | Surgeon (Tier-2 Editor) | `8080` | `Qwen2.5-32B` |

---

## Stage-by-Stage Breakdown

### Stage 1 — Map (`orin-nano`, `192.168.1.116:8003`)

**What it does:** Builds a structured understanding of the entire repository so downstream LLM stages never need to see raw files.

**How it works:**

1. `mapper_client.build_repo_tarball()` packages the live working directory **in memory**, excluding `.git`, `venv`, `__pycache__`, and `*.log` files.
2. The tarball is streamed to `POST /map` on `orin-nano:8003`.
3. `orin-nano` parses the codebase and returns two artifacts:
   - A **compact Markdown AST/Contract map** — a human-readable summary of Python ASTs, HTML/CSS/JS web contracts, and JSON/YAML key maps.
   - **Structured line spans** — precise line-number ranges for every function, class, and block.

This map is the single source of truth for all subsequent stages. The Scout and Surgeon both receive it so they can reason about cross-file dependencies without loading entire files.

---

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — `Qwen2.5-Coder-14B`)

**What it does:** Acts as the **Tier-1 Tactician**. Given the AST map and the user's task description, it identifies the *minimal* set of files and line ranges that need editing.

**How it works:**

1. `scout_and_surgery.py` constructs a prompt containing the task and the full Markdown map, then calls `z170n` via an OpenAI-compatible client (`base_url=Z170N_LLM_URL`, `temperature=0.0`, `max_tokens=1024`).
2. The model returns strict JSON: `{"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}`.
3. `mapper_client.slice_lines()` extracts numbered code slices from the live repo. If a file is **≤ 140 lines**, the full file is returned to preserve surrounding block context.

The Scout never generates edits — it only decides *where* edits are needed. This separation keeps the smaller 14B model focused on a narrow, reliable task.

---

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — `Qwen2.5-32B`)

**What it does:** The **Tier-2 Editor**. Receives the Contract Map and exact code slices, then generates verbatim `search` / `replace` hunks.

**How it works:**

1. The Surgeon prompt includes the full AST map and the numbered code slices from Stage 2.
2. The 32B model returns `{"summary": "...", "edits": [...]}`, where each edit contains a `search` block (the exact existing code) and a `replace` block (the new code).
3. **Self-heal retry:** If a `search` block fails to match on the first pass, the pipeline automatically retries once with a 1-shot correction prompt.

The search/replace format is intentionally verbatim — it avoids the ambiguity of line-number-based patches and makes verification straightforward.

---

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies edits in an isolated sandbox, verifies correctness, and stages the result for human review.

**How it works:**

1. `verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`).
2. Edits are applied using **whitespace-tolerant span matching** with automatic indentation alignment.
3. The patched tree is re-POSTed to `orin-nano:8003/map` for a second AST parse.
4. **Rejection criteria:**
   - Any patch introducing a `PYTHON_SYNTAX_ERROR` is rejected outright.
   - Broken HTML/JS/FastAPI contracts are reported.
5. Verified unified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

This stage guarantees that no syntactically broken or contract-violating code ever reaches the approval gate.

---

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the human operator and waits for explicit approval.

**How it works:**

1. Raphael's web UI (served by `uvicorn` on `ai-master:8090`) renders the unified diff with two buttons: **Approve & Apply Patch** and **Discard**.
2. Approval triggers `POST /api/approve-patch`, which writes the verified changes to the live repository files.
3. After applying, `reload_registry()` hot-reloads the affected services automatically.
4. Discarding simply deletes the pending patch file — no files are touched.

---

## Deployment & Wiring

### How `ai-master` Runs the Pipeline

The `ai-master` node is provisioned via an Ansible playbook (`ai-master.yml`) that:

- Creates the `~/lab-runner` directory and `tools/` subfolder.
- Sets up a Python virtual environment at `~/lab-runner/.venv` with dependencies: `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs`.
- Deploys a **systemd user service** (`raphael.service`) that runs `uvicorn web:app --host 127.0.0.1 --port 8090` with `Restart=always`.
- Enables systemd linger for user `maynard` so the service persists across reboots.

The Scout & Surgeon pipeline is invoked as a skill via `scout_and_surgery` with parameters `{"repo": "lab-runner" | "homelab-iac", "task": "<spec>"}`. The orchestrator (`scout_and_surgery.py`) then drives all five stages sequentially, making HTTP calls to `orin-nano:8003`, `z170n:8080`, and `agx-orin:8080` as needed.

### Data Flow Summary

| Step | From | To | Payload |
|------|------|----|---------|
| 1 | `ai-master` | `orin-nano:8003` | Repo tarball → `POST /map` |
| 2 | `ai-master` | `z170n:8080` | AST map + task prompt |
| 3 | `ai-master` | `agx-orin:8080` | Contract map + code slices |
| 4 | `ai-master` | `orin-nano:8003` | Patched tree → `POST /map` (verification) |
| 5 | `ai-master` | Human | Unified diff in web UI |

### Key Design Decisions

- **No direct file writes until approval** — all edits are staged in `.pending_tools/` as JSON.
- **Two-model split** — the 14B Scout handles tactical slicing cheaply; the 32B Surgeon handles precise code generation where quality matters most.
- **Double AST verification** — the repo is mapped before and after patching, catching syntax errors and contract breakage automatically.
- **Whitespace-tolerant matching** — the Surgeon's search blocks don't need byte-perfect indentation, reducing false rejections.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:12 AM EST.*
