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

**What it does:** Builds a structured understanding of the entire repository so downstream LLM stages can reason about code without seeing every byte.

**How it works:**

1. `mapper_client.build_repo_tarball()` packages the live working directory **in memory**, excluding `.git`, `venv`, `__pycache__`, and `*.log` files.
2. The tarball is streamed to `orin-nano` via `POST /map`.
3. `orin-nano` parses the codebase and returns two artifacts:
   - A **compact Markdown AST/Contract map** — a human-readable summary of Python ASTs, HTML/CSS/JS web contracts, and JSON/YAML key maps.
   - **Structured line spans** — precise line-range metadata used by later stages to extract exact code slices.

This map is the single source of structural truth for the entire pipeline. Every subsequent stage references it.

---

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — `Qwen2.5-Coder-14B`)

**What it does:** Acts as the **Tier-1 Tactician**. Given the compact map and the user's task description, it identifies the *minimal* set of files and line ranges that need to change — nothing more.

**How it works:**

1. `scout_and_surgery.py` constructs a prompt containing the task and the Markdown map, then sends it to `z170n`'s OpenAI-compatible endpoint (`base_url=Z170N_LLM_URL`, `temperature=0.0`, `max_tokens=1024`).
2. The model returns strict JSON: `{"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}`.
3. `mapper_client.slice_lines()` extracts the numbered code slices from the live repo. If a file is **140 lines or fewer**, the full file is returned to preserve surrounding block context.

The Scout's job is deliberately narrow — it never generates edits. It only decides *where* edits are needed, keeping the 14B model's workload tractable and its output reliable.

---

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — `Qwen2.5-32B`)

**What it does:** The **Tier-2 Editor**. Receives the Contract Map and exact code slices, then generates verbatim `search` / `replace` hunks.

**How it works:**

1. The Surgeon prompt includes the map and the precise code slices from Stage 2.
2. The 32B model generates structured edits: `{"summary": "...", "edits": [...]}`, where each edit is a `search`/`replace` pair.
3. **Self-heal retry:** If a search block fails to match on the first pass, the pipeline automatically retries once. This handles minor whitespace or formatting drift without human intervention.

The Surgeon is the only stage that produces actual code changes, and it does so in a structured, verifiable format rather than free-form text.

---

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies the proposed edits in an isolated sandbox, verifies correctness, and stages the result for human review.

**How it works:**

1. `verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`).
2. Edits are applied using **whitespace-tolerant span matching** and **automatic indentation alignment** — this prevents false failures from minor formatting differences.
3. The patched tree is re-POSTed to `orin-nano:8003/map` for a second AST parse.
4. **Rejection criteria:**
   - Any patch that introduces a `PYTHON_SYNTAX_ERROR` is rejected outright.
   - Broken HTML/JS/FastAPI contracts are reported.
5. Verified unified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

At this point, the live repository is **untouched**. The patch sits in `.pending_tools/` awaiting human approval.

---

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the user and waits for explicit approval before any file is modified.

**How it works:**

1. Raphael's web UI (served by `uvicorn` on `ai-master:8090`) renders the unified diff with two buttons:
   - **Approve & Apply Patch** — triggers `POST /api/approve-patch`
   - **Discard** — removes the pending patch
2. Only after explicit user approval are live repository files updated.
3. Following approval, `reload_registry()` performs automatic hot-reloading so changes take effect immediately.

---

## Deployment & Wiring

### How `ai-master` Runs the Pipeline

The `ai-master` node is provisioned via the `ai-master.yml` Ansible playbook. Key deployment details:

| Component | Detail |
|-----------|--------|
| **User** | `maynard` (home: `/home/maynard`) |
| **Runner directory** | `/home/maynard/lab-runner` |
| **Python venv** | `~/lab-runner/.venv` (created by Ansible) |
| **Dependencies** | `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs` |
| **Systemd unit** | `raphael.service` (user-scoped, `~/.config/systemd/user/`) |
| **ExecStart** | `~/lab-runner/.venv/bin/uvicorn web:app --host 127.0.0.1 --port 8090` |
| **Restart policy** | `Restart=always`, `RestartSec=3` |
| **Linger** | Enabled via `loginctl enable-linger maynard` so the service persists across reboots |
| **State path** | `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` |

The `scout_and_surgery` tool is invoked by passing `{"repo": "lab-runner" | "homelab-iac", "task": "<clear technical specification>"}`. The orchestrator module (`scout_and_surgery.py`) then drives all five stages sequentially, calling out to `orin-nano`, `z170n`, and `agx-orin` over the network at the ports listed above.

### Data Flow Summary

| Step | From | To | Payload |
|------|------|----|---------|
| 1 | `ai-master` | `orin-nano:8003` | Repo tarball → `POST /map` |
| 2 | `ai-master` | `z170n:8080` | Markdown map + task → chat completion |
| 3 | `ai-master` | `agx-orin:8080` | Map + code slices → chat completion |
| 4 | `ai-master` | `orin-nano:8003` | Patched tree → `POST /map` (verification) |
| 5 | `ai-master` (web UI) | User | Unified diff → approve/discard |

The pipeline is fully synchronous from the orchestrator's perspective — each stage completes before the next begins — and all LLM calls use `temperature=0.0` for determinism.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:52 UTC.*
