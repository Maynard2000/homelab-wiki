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
   - **Structured line spans** — precise line-number ranges for every function, class, and block, used later for surgical edits.

This map is the single source of truth for what exists in the repo. The Scout and Surgeon never see raw files directly; they work from this map and the extracted slices it enables.

---

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — `Qwen2.5-Coder-14B`)

**What it does:** Acts as a **Tier-1 Tactician** — it reads the compact map and the user's task description, then identifies the **minimal set of files and line ranges** that need to change.

**How it works:**

1. `scout_and_surgery.py` constructs a prompt containing the task specification and the full Markdown map.
2. The prompt is sent to `z170n`'s OpenAI-compatible API (`base_url=Z170N_LLM_URL`) with `temperature=0.0` and `max_tokens=1024` for deterministic output.
3. The Scout returns strict JSON: `{"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}`.
4. `mapper_client.slice_lines()` then extracts the actual numbered code for each slice. If a file is **≤ 140 lines**, the full file is returned instead of just the slice — this preserves surrounding block context so the Surgeon doesn't make edits that break adjacent code.

The 14B model is deliberately chosen here: the Scout's job is narrow (identify files and ranges), so a smaller, faster model suffices and keeps latency low.

---

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — `Qwen2.5-32B`)

**What it does:** The **Tier-2 Editor** — it receives the Contract Map plus the exact code slices and generates precise `search`/`replace` hunks.

**How it works:**

1. The Surgeon prompt includes the full Contract Map (so it understands cross-file dependencies) and the numbered code slices from Stage 2.
2. It generates structured edits: `{"summary": "...", "edits": [...]}`, where each edit is a verbatim `search` block (the exact text to find) and a `replace` block (the new text).
3. **Self-heal retry:** If a `search` block fails to match on the first pass (e.g., due to whitespace drift), the pipeline automatically retries once with a corrected prompt.

The 32B model is used here because generating correct, contextually-aware code edits requires deeper reasoning than the Scout's file-selection task.

---

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies the Surgeon's edits in an isolated sandbox, verifies correctness, and stages the result for human review.

**How it works:**

1. `verify_and_diff_edits()` copies the entire repository into a temporary directory (`/tmp/raphael_surgery_*`).
2. Edits are applied using **whitespace-tolerant span matching** with automatic indentation alignment — this prevents failures from minor formatting differences.
3. The patched tree is re-POSTed to `orin-nano:8003/map` for a second AST pass.
4. **Rejection criteria:**
   - Any patch that introduces a `PYTHON_SYNTAX_ERROR` is rejected outright.
   - Broken HTML/JS/FastAPI contracts are reported.
5. Verified unified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

This stage is the safety net — nothing reaches disk until it passes both syntax and contract verification.

---

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the user and waits for explicit approval before touching any live file.

**How it works:**

1. Raphael's web UI (served by `uvicorn` on `ai-master:8090`) renders the unified diff with two buttons: **Approve & Apply Patch** and **Discard**.
2. Approval triggers `POST /api/approve-patch`, which writes the verified changes to the live repository.
3. After applying, `reload_registry()` is called automatically to hot-reload any affected Raphael skills or tools — no restart required.

---

## Deployment & Wiring

### How `ai-master` Runs the Pipeline

The `ai-master` node is provisioned via an Ansible playbook (`ai-master.yml`) that:

| Task | Detail |
|------|--------|
| **Python venv** | Created at `~/lab-runner/.venv` with `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs` |
| **Systemd service** | `raphael.service` (user-scoped) runs `uvicorn web:app --host 127.0.0.1 --port 8090` |
| **Linger** | `loginctl enable-linger maynard` ensures the service persists across reboots |
| **Restart policy** | `Restart=always`, `RestartSec=3` |
| **State path** | `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` |

The `scout_and_surgery.py` module is invoked as a tool within the Raphael runner. When a user requests a code edit, the orchestrator calls `fetch_repo_map()` (Stage 1), then sequentially calls the Scout and Surgeon LLM endpoints, runs sandbox verification, and presents the diff — all within a single tool invocation.

### Data Flow Summary

| Step | Data Shape | Transport |
|------|-----------|-----------|
| Repo → Mapper | Tarball (filtered) | `POST /map` to `orin-nano:8003` |
| Mapper → Scout | Markdown map + spans | In-memory string |
| Scout → Slice Extractor | JSON slice list | In-memory JSON |
| Slices + Map → Surgeon | Prompt with code | OpenAI API to `agx-orin:8080` |
| Surgeon → Verifier | Search/replace hunks | In-memory JSON |
| Verifier → Staging | Unified diff JSON | Written to `.pending_tools/` |
| Staging → User | Rendered diff | Web UI on `ai-master:8090` |
| User approval → Disk | Patch applied | `POST /api/approve-patch` |

### Key Design Decisions

- **No direct file writes until approval** — the sandbox copy in `/tmp/raphael_surgery_*` ensures the live repo is never at risk.
- **Two-model split** — the 14B Scout handles fast, narrow file selection; the 32B Surgeon handles complex, context-aware code generation. This balances speed against edit quality.
- **Contract verification loop** — re-mapping after patching catches syntax errors and broken cross-file contracts that a single-pass edit would miss.
- **Whitespace-tolerant matching** — prevents edit failures from minor indentation differences between the map's representation and the actual file.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:45 UTC.*
