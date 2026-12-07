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
   - **Structured line spans** — precise line-number ranges for every function, class, and contract boundary.

This map is the single source of truth for all downstream stages. The Scout and Surgeon never see the full repo; they work from this map plus targeted slices.

---

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — `Qwen2.5-Coder-14B`)

**What it does:** Acts as a **Tier-1 Tactician** — it reads the AST map and the user's task description, then identifies the *minimal* set of files and line ranges that need to change.

**How it works:**

1. `scout_and_surgery.py` constructs a prompt containing the Markdown map and the task specification, then sends it to `z170n` via an OpenAI-compatible client (`base_url=Z170N_LLM_URL`, `temperature=0.0`, `max_tokens=1024`).
2. The Scout returns strict JSON: `{"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}`.
3. `mapper_client.slice_lines()` extracts the numbered code slices from the live repo. If a file is **≤ 140 lines**, the full file is returned to preserve surrounding block context.

The Scout's job is deliberately narrow — it selects, it does not edit. This keeps the 14B model's workload tractable and avoids hallucinated edits.

---

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — `Qwen2.5-32B`)

**What it does:** The **Tier-2 Editor** — it receives the Contract Map and the exact code slices, then generates verbatim `search` / `replace` hunks.

**How it works:**

1. The Surgeon prompt includes the full AST map (for cross-file context) and the precise numbered slices from Stage 2.
2. It returns `{"summary": "...", "edits": [...]}` where each edit contains a `search` block (the exact text to find) and a `replace` block (the new text).
3. **Self-heal retry:** If a `search` block fails to match on the first pass, the pipeline automatically retries once — giving the 32B model a second chance to produce an exact match.

The search/replace format is intentionally verbatim rather than diff-based, because it's more reliable for LLM-generated edits and easier to validate mechanically.

---

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

**What it does:** Applies the Surgeon's edits in an isolated sandbox, verifies correctness, and stages the result for human review.

**How it works:**

1. `verify_and_diff_edits()` copies the entire repository into a temporary directory (`/tmp/raphael_surgery_*`).
2. Edits are applied using **whitespace-tolerant span matching** with automatic indentation alignment — this handles minor formatting drift between the LLM's output and the actual file.
3. The patched tree is re-POSTed to `orin-nano:8003/map` for a second AST parse.
4. **Rejection criteria:**
   - Any patch that introduces a `PYTHON_SYNTAX_ERROR` is rejected outright.
   - Broken HTML/JS/FastAPI contracts are reported (but may be flagged rather than hard-blocked).
5. Verified unified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

This stage is the safety net — no untested code ever reaches the approval gate.

---

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

**What it does:** Presents the staged diff to the operator and waits for explicit approval before touching live files.

**How it works:**

1. Raphael's web UI (served by `uvicorn` on `ai-master:8090`) renders the unified diff with two buttons: **Approve & Apply Patch** and **Discard**.
2. Approval triggers `POST /api/approve-patch`, which writes the verified changes to the live repository.
3. After applying, `reload_registry()` hot-reloads the affected modules so changes take effect immediately without a full restart.
4. If discarded, the pending patch file remains on disk for audit but no live files are modified.

---

## Deployment & Wiring

### How `ai-master` Runs the Pipeline

The `ai-master` node is provisioned via an Ansible playbook (`ai-master.yml`) that:

| Task | Detail |
|------|--------|
| **Python venv** | Created at `~/lab-runner/.venv` with `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs` |
| **Systemd unit** | `raphael.service` (user-scoped) runs `uvicorn web:app --host 127.0.0.1 --port 8090` with `Restart=always` |
| **Linger** | `loginctl enable-linger maynard` ensures the service persists across reboots |
| **Shell aliases** | `lab` → `runner.py`, `lab-tool` → `make_tool.py` added to `.bashrc` |

The pipeline is invoked by passing `{"repo": "lab-runner" | "homelab-iac", "task": "<spec>"}` to the `scout_and_surgery` skill. The orchestrator (`scout_and_surgery.py`) then drives all five stages sequentially, making HTTP calls to `orin-nano:8003`, `z170n:8080`, and `agx-orin:8080` as needed.

### Data Flow Summary

| Step | From | To | Payload |
|------|------|----|---------|
| 1 | `ai-master` | `orin-nano:8003` | Repo tarball → Markdown AST map + spans |
| 2 | `ai-master` | `z170n:8080` | AST map + task → JSON slice list |
| 3 | `ai-master` | `agx-orin:8080` | AST map + code slices → search/replace edits |
| 4 | `ai-master` | `orin-nano:8003` | Patched tree → syntax/contract verification |
| 5 | `ai-master` | Human | Unified diff → approve or discard |

Every stage is deterministic and auditable. The only non-deterministic element — LLM inference — is bracketed by mechanical verification on both sides (AST parsing before and after), ensuring that even if a model hallucinates, the patch is either corrected by self-heal or rejected before it can cause harm.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:19 AM EST.*
