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
2. The tarball is streamed to `orin-nano` via `POST /map`.
3. `orin-nano` parses the codebase and returns two artifacts:
   - A **compact Markdown AST/Contract map** — a human-readable summary of Python ASTs, HTML/CSS/JS web contracts, and JSON/YAML key structures.
   - **Structured line spans** — precise line-number ranges for every symbol, enabling surgical slicing in later stages.

This map is the single source of truth for the rest of the pipeline. The Scout sees it; the Surgeon sees it; the verifier re-generates it after edits to confirm nothing broke.

---

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — `Qwen2.5-Coder-14B`)

**What it does:** Acts as a **Tier-1 Tactician** — it reads the compact map and the user's task description, then identifies the *minimal* set of files and line ranges that need to change.

**How it works:**

1. `scout_and_surgery.py` constructs a prompt containing the task and the Markdown map, then calls `z170n`'s OpenAI-compatible API (`temperature=0.0`, `max_tokens=1024`).
2. The Scout returns strict JSON: `{"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}`.
3. `mapper_client.slice_lines()` extracts the numbered code slices from the live repo. If a file is **140 lines or fewer**, the full file is returned to preserve surrounding block context for the Surgeon.

The Scout never generates code — it only decides *where* changes are needed. This separation keeps the smaller 14B model focused on a narrow, well-defined task.

---

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — `Qwen2.5-32B`)

**What it does:** The **Tier-2 Editor** — it receives the Contract Map and the exact code slices, then generates verbatim `search` / `replace` hunks.

**How it works:**

1. The Surgeon prompt includes the map, each code slice, and the task specification.
2. It returns structured JSON: `{"summary": "...", "edits": [...]}`, where each edit contains a `search` block (the exact text to find) and a `replace` block (the new text).
3. **Self-heal retry:** If a `search` block fails to match on the first pass, the pipeline automatically retries once — giving the 32B model a second chance to produce a correct match without human intervention.

The use of search/replace hunks (rather than full-file rewrites) is deliberate: it minimizes the blast radius of any single edit and makes verification straightforward.

---

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies the Surgeon's edits in an isolated sandbox, verifies correctness, and stages the result for human review.

**How it works:**

1. `verify_and_diff_edits()` copies the entire repository into a temporary directory (`/tmp/raphael_surgery_*`).
2. Edits are applied using **whitespace-tolerant span matching** with automatic indentation alignment — this handles minor formatting differences between the Surgeon's output and the actual file content.
3. The patched tree is re-POSTed to `orin-nano:8003/map` for a fresh AST/contract scan.
4. **Hard rejection:** Any patch that introduces a `PYTHON_SYNTAX_ERROR` is immediately rejected. Broken HTML/JS/FastAPI contracts are reported but may be flagged as warnings.
5. Verified unified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

At this point, the live repository is **untouched**. The diff sits on disk as a pending patch.

---

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the user and waits for explicit approval before any file is modified.

**How it works:**

1. Raphael's web UI (served by `uvicorn` on `ai-master:8090`) renders the unified diff with two buttons: **Approve & Apply Patch** and **Discard**.
2. Approval triggers `POST /api/approve-patch`, which copies the verified edits into the live repository.
3. After applying, `reload_registry()` is called automatically to hot-reload any changed tools or skills — no restart required.

This is the only point in the entire pipeline where a human decision is required. Everything before Stage 5 is fully automated and reversible.

---

## Deployment & Wiring

### How `ai-master` Runs the Pipeline

The `ai-master` node is provisioned via an Ansible playbook (`ai-master.yml`) that:

- Creates the `~/lab-runner/tools/` directory structure.
- Sets up a Python virtual environment at `~/lab-runner/.venv` with dependencies: `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs`.
- Deploys a **systemd user service** (`raphael.service`) that runs `uvicorn web:app --host 127.0.0.1 --port 8090` with `Restart=always` and `RestartSec=3`.
- Enables **linger** for the `maynard` user so the service persists across reboots without an active login session.

The Scout & Surgeon modules are invoked as tools within this runner — they are not standalone services but are called by the orchestrator when a code-editing task is triggered.

### Data Flow Summary

| Step | From | To | Protocol | Payload |
|------|------|----|----------|---------|
| Map request | `ai-master` | `orin-nano:8003` | HTTP POST `/map` | Tarball of repo (in memory) |
| Map response | `orin-nano` | `ai-master` | HTTP response | Markdown map + line spans |
| Scout request | `ai-master` | `z170n:8080` | OpenAI chat API | Map + task prompt |
| Scout response | `z170n` | `ai-master` | OpenAI chat API | JSON slices |
| Surgeon request | `ai-master` | `agx-orin:8080` | OpenAI chat API | Map + slices + task |
| Surgeon response | `agx-orin` | `ai-master` | OpenAI chat API | JSON search/replace edits |
| Verify request | `ai-master` | `orin-nano:8003` | HTTP POST `/map` | Patched tarball |
| Stage diff | `ai-master` | Disk | File write | `patch_<repo>_<timestamp>.json` |
| Apply patch | User → `ai-master:8090` | Disk | `POST /api/approve-patch` | Live file updates |

### Key Design Decisions

- **No GPU on `ai-master`:** The orchestrator runs on a Lenovo desktop with an Intel i5-8500T and no discrete GPU. All LLM inference is offloaded to the three GPU nodes.
- **Temperature 0.0 for Scout:** The Scout operates deterministically — it must return the same slice selection for the same input every time.
- **140-line threshold:** Files under 140 lines are sent whole to the Surge

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 00:43 UTC.*
