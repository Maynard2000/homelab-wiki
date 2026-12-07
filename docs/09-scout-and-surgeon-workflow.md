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

**What it does:** Builds a structured understanding of the entire repository so downstream LLMs don't need to see raw source code.

**How it works:**

1. `mapper_client.build_repo_tarball()` packages the live working directory **in memory**, excluding `.git`, `venv`, `__pycache__`, and `*.log` files.
2. The tarball is streamed to `POST /map` on `orin-nano:8003`.
3. `orin-nano` parses the codebase and returns two artifacts:
   - A **compact Markdown AST/Contract map** — a human-readable summary of Python ASTs, HTML/CSS/JS web contracts, and JSON/YAML key maps.
   - **Structured line spans** — precise line-number ranges for every symbol, enabling surgical slicing later.

This map is the single source of truth for the rest of the pipeline. The Scout and Surgeon never see the full repo; they work from this compressed representation.

---

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080`)

**What it does:** Acts as the **Tier-1 Tactician** — it reads the AST map and the user's task description, then identifies the *minimal* set of files and line ranges that need editing.

**How it works:**

1. `scout_and_surgery.py` sends a prompt to `z170n` via an OpenAI-compatible client (`base_url=Z170N_LLM_URL`, `temperature=0.0`, `max_tokens=1024`).
2. The Scout returns strict JSON: `{"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}`.
3. `mapper_client.slice_lines()` extracts the numbered code slices from the repo. If a file is **≤ 140 lines**, the full file is returned to preserve surrounding block context.

The Scout's job is deliberately narrow: it does **not** generate code. It only decides *where* changes are needed, keeping the attack surface small and the context window tight.

---

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080`)

**What it does:** The **Tier-2 Editor** — a larger model (`Qwen2.5-32B`) that receives the Contract Map plus the exact code slices and generates verbatim search/replace hunks.

**How it works:**

1. The Surgeon receives the Markdown map and the numbered slices from Stage 2.
2. It produces structured edits: `{"summary": "...", "edits": [...]}`, where each edit is a `search` / `replace` pair.
3. **Self-heal retry:** If a `search` block fails to match on the first pass, the pipeline automatically retries once with adjusted context. This handles minor whitespace or indentation drift without human intervention.

The Surgeon is the only stage that generates new code. By isolating it behind the Scout's minimal slice selection, the system reduces hallucination risk and keeps token usage efficient.

---

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies the proposed edits in an isolated sandbox, verifies correctness, and stages the result for human review. **Nothing touches the live repo yet.**

**How it works:**

1. `verify_and_diff_edits()` copies the entire repository into a temporary directory (`/tmp/raphael_surgery_*`).
2. Edits are applied using **whitespace-tolerant span matching** with automatic indentation alignment.
3. The patched tree is re-POSTed to `orin-nano:8003/map` for a second AST pass.
4. **Rejection criteria:**
   - Any patch introducing a `PYTHON_SYNTAX_ERROR` is rejected outright.
   - Broken HTML/JS/FastAPI contracts are reported.
5. Verified unified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

This sandbox step is the safety net. The live repository is never modified during verification.

---

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the user and waits for explicit approval before any file is written.

**How it works:**

1. Raphael's web UI (served by `uvicorn` on `ai-master:8090`) renders the unified diff with two buttons: **Approve & Apply Patch** and **Discard**.
2. Approval triggers `POST /api/approve-patch`, which writes the verified changes to the live repository.
3. After applying, `reload_registry()` hot-reloads the affected services automatically.

This is the final gate. The pipeline is designed so that no code ever reaches disk without a human saying yes.

---

## Deployment & Wiring

### How `ai-master` Runs the Pipeline

The `ai-master` node is provisioned via an Ansible playbook (`ai-master.yml`) that:

- Creates the `~/lab-runner` directory structure and `tools/` subfolder.
- Sets up a Python virtual environment at `~/lab-runner/.venv` with dependencies: `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs`.
- Deploys a **systemd user service** (`raphael.service`) that runs `uvicorn web:app --host 127.0.0.1 --port 8090` with `Restart=always` and `RestartSec=3`.
- Enables **systemd linger** for the `maynard` user so services persist across reboots.

The Scout & Surgeon modules are invoked as tools within this runner. When a user requests a code edit, the pipeline executes as a tool call inside the Raphael session — no separate deployment is needed.

### Data Flow Summary

| Step | From | To | Payload |
|------|------|----|---------|
| Map | `ai-master` | `orin-nano:8003` | Repo tarball (filtered) |
| Map response | `orin-nano:8003` | `ai-master` | Markdown AST map + line spans |
| Scout | `ai-master` | `z170n:8080` | AST map + task description |
| Scout response | `z170n:8080` | `ai-master` | JSON slice list |
| Slice extraction | `ai-master` (local) | — | Numbered code slices |
| Surgeon | `ai-master` | `agx-orin:8080` | Contract map + slices |
| Surgeon response | `agx-orin:8080` | `ai-master` | Search/replace edit hunks |
| Verify | `ai-master` | `orin-nano:8003` | Patched tree (sandbox) |
| Stage | `ai-master` (local) | `.pending_tools/` | Unified diff JSON |
| Approve | User (web UI) | `ai-master` | `POST /api/approve-patch` |

### Key Design Decisions

- **No GPU on `ai-master`:** The orchestrator runs on a Lenovo i5-8500T with no discrete GPU. All LLM inference is offloaded to `z170n` and `agx-orin`.
- **Temperature 0.0 for Scout:** Deterministic slice selection — no creative freedom, just precise targeting.
- **Two-model split:** The 14B Scout handles tactical decisions cheaply; the 32B Surgeon handles code generation where quality matters most.
- **Sandbox-first verification:** Edits are always tested in `/tmp` before staging, preventing broken code from reaching the live repo.
- **Human-in-the-loop:** The approval gate is non-negotiable. Every patch requires explicit user action through the web UI.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:39 AM EST.*
