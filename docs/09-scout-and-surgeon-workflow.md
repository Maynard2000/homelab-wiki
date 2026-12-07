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
   - **Structured line spans** — precise line-number ranges for every function, class, and block, used later for surgical slicing.

This map is the single source of truth for what exists in the repo. Every downstream stage references it rather than re-reading raw files.

---

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — `Qwen2.5-Coder-14B`)

**What it does:** Acts as the **Tier-1 Tactician** — reads the map and the user's task, then identifies the *minimal* set of files and line ranges that need editing.

**How it works:**

1. The orchestrator sends a prompt to `z170n` via an OpenAI-compatible API client (`base_url` pointing at `z170n:8080`, `temperature=0.0`, `max_tokens=1024`).
2. The prompt instructs the model to return **strict JSON only**:
   ```json
   {"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}
   ```
3. `mapper_client.slice_lines()` then extracts the actual numbered code for each slice. If a file is **140 lines or fewer**, the full file is returned to preserve surrounding block context.

The Scout never generates edits — it only decides *where* edits are needed. This separation keeps the smaller 14B model focused on a narrow, reliable task.

---

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — `Qwen2.5-32B`)

**What it does:** The **Tier-2 Editor** — receives the Contract Map and exact code slices, then generates verbatim search/replace hunks.

**How it works:**

1. The Surgeon receives the full Markdown map plus the extracted code slices.
2. It outputs structured edits:
   ```json
   {"summary": "...", "edits": [{"search": "...", "replace": "..."}]}
   ```
3. Each edit is a **verbatim search/replace pair** — the `search` block must match existing code exactly (whitespace-tolerant), and the `replace` block is the new code.
4. **Self-heal retry:** If a `search` block fails to match on the first pass, the pipeline automatically retries once, giving the 32B model a second chance to produce a correct match.

The larger 32B model handles this stage because generating syntactically correct replacement code requires deeper reasoning than slice selection.

---

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies edits in an isolated sandbox, verifies correctness, and stages the result — all without touching the live repository.

**How it works:**

1. `verify_and_diff_edits()` copies the entire repository into a temporary directory (`/tmp/raphael_surgery_*`).
2. Edits are applied using **whitespace-tolerant span matching** with automatic indentation alignment.
3. The patched tree is re-POSTed to `orin-nano:8003/map` for a second AST pass.
4. **Rejection criteria:**
   - Any patch introducing a `PYTHON_SYNTAX_ERROR` is **rejected outright**.
   - Broken HTML/JS/FastAPI contracts are **reported** (flagged but not silently ignored).
5. Verified unified diffs are written to:
   ```
   ~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json
   ```

This stage is the safety net — no unverified code ever reaches the approval gate.

---

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the user and waits for explicit approval before any file is modified.

**How it works:**

1. Raphael's web UI (served by `uvicorn` on `ai-master:8090`) renders the unified diff with two buttons:
   - **Approve & Apply Patch** — triggers `POST /api/approve-patch`
   - **Discard** — removes the staged patch
2. Only after explicit user approval are live repository files updated.
3. Following approval, `reload_registry()` is called automatically to **hot-reload** any changed modules without restarting the service.

---

## Deployment & Wiring

### How `ai-master` Runs the Pipeline

The `ai-master` node is provisioned via an Ansible playbook (`ai-master.yml`) that:

| Step | Detail |
|------|--------|
| **User** | `maynard` (UID 1000) |
| **Working directory** | `/home/maynard/lab-runner` |
| **Virtual environment** | `/home/maynard/lab-runner/.venv` |
| **Python dependencies** | `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs` |
| **Systemd unit** | `raphael.service` (user-scoped, `~/.config/systemd/user/`) |
| **ExecStart** | `uvicorn web:app --host 127.0.0.1 --port 8090` |
| **Restart policy** | `Restart=always`, `RestartSec=3` |
| **Linger** | Enabled via `loginctl enable-linger maynard` so the service persists across reboots |

The `scout_and_surgery.py` module is invoked as a tool within the Raphael runner. When a user requests a code edit, the orchestrator calls `scout_and_surgery` with a `repo` name and a `task` specification, then drives the 5-stage pipeline end-to-end.

### Data Flow Summary

| Transition | Protocol | Payload |
|------------|----------|---------|
| `ai-master` → `orin-nano` | HTTP `POST /map` | Tarball of repo (excludes `.git`, `venv`, `__pycache__`, `*.log`) |
| `orin-nano` → `ai-master` | HTTP response | Markdown AST map + structured line spans |
| `ai-master` → `z170n` | OpenAI-compatible API (`:8080`) | Prompt with map + task; expects JSON slices |
| `ai-master` → `agx-orin` | OpenAI-compatible API (`:8080`) | Map + code slices; expects JSON search/replace edits |
| `ai-master` → `orin-nano` (verify) | HTTP `POST /map` | Patched tree from `/tmp/raphael_surgery_*` |
| `ai-master` → disk | File write | `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` |
| User → `ai-master` | `POST /api/approve-patch` | Approval signal; triggers live file update + `reload_registry()` |

### Key Design Decisions

- **No raw code in prompts to the Scout:** The 14B model sees only the compact map, reducing token count and hallucination risk.
- **Verbatim search/replace over full-file rewrites:** Edits are surgical, minimizing the blast radius of any single

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:53 AM EST.*
