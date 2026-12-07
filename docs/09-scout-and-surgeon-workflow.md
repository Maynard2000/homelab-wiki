# Scout & Surgeon AST Code-Editing Workflow

## What Is Installed and Configured

The **Scout & Surgeon** pipeline is a multi-file, AI-assisted code-editing system that lets Raphael safely modify repositories (`~/lab-runner`, `~/homelab-iac`, and future edge/microcontroller repos) across a three-node GPU cluster. No file is ever touched on disk until a human explicitly approves the staged diff through the web UI.

Two Python modules implement the entire pipeline:

| Module | Location | Role |
|--------|----------|------|
| `scout_and_surgery.py` | `~/lab-runner/tools/` | Orchestrates the full 5-stage pipeline |
| `mapper_client.py` | `~/lab-runner/tools/` | Builds tarballs, extracts code slices, posts to the AST mapper |

These modules run inside the `lab-runner` Python virtual environment on **ai-master**, which is provisioned by the Ansible playbook `ai-master.yml`. That playbook installs the core dependencies (`openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs`) into `~/lab-runner/.venv` and deploys a user-level systemd unit (`raphael.service`) that keeps the web runner alive on port **8090**.

---

## Cluster Nodes & Ports

| Node | IP | Role in Pipeline | Port | Model / Service |
|------|----|-------------------|------|-----------------|
| `ai-master` | `192.168.1.102` | Orchestrator, web UI, sandbox verification | `8090` | Raphael web runner (uvicorn) |
| `orin-nano` | `192.168.1.116` | AST mapper & contract verifier | `8003` | Code parser / contract checker |
| `z170n` | `192.168.1.103` | Scout (Tier-1 Tactician) | `8080` | `Qwen2.5-Coder-14B` |
| `agx-orin` | `192.168.1.128` | Surgeon (Tier-2 Editor) | `8080` | `Qwen2.5-32B` |

---

## What Each Component Does (Plain English)

### Stage 1 — Map (`orin-nano:8003`)

`mapper_client.build_repo_tarball()` packages the live working directory **in memory**, excluding `.git`, `venv`, `__pycache__`, and `*.log` files, then streams it to `POST /map` on orin-nano. The mapper returns a compact Markdown AST/Contract map plus structured line spans. This map gives the downstream LLMs a structural understanding of the codebase — Python ASTs, HTML/CSS/JS web contracts, and JSON/YAML key maps — without needing to see every file.

### Stage 2 — Scout (`z170n:8080`, Qwen2.5-Coder-14B)

The Scout is a **Tier-1 Tactician**. It receives the compact map and the user's task description, then identifies only the **minimal** target files and line ranges needed to implement the change. It returns strict JSON:

```json
{"slices": [{"file": "relative/path.py", "start_line": 10, "end_line": 45}]}
```

The Scout runs at `temperature=0.0` with a 120-second timeout and a 1024-token output limit. After the Scout responds, `mapper_client.slice_lines()` extracts numbered code slices from the repository. If a target file is 140 lines or fewer, the full file is returned to preserve surrounding block context.

### Stage 3 — Surgeon (`agx-orin:8080`, Qwen2.5-32B)

The Surgeon is the **Tier-2 Editor**. It receives the Contract Map and the exact code slices selected by the Scout, then generates verbatim `search` / `replace` hunks:

```json
{"summary": "...", "edits": [...]}
```

If a search block fails to match on the first pass, the Surgeon includes a **1-shot automatic self-heal retry** — it gets one chance to correct its own output before the pipeline moves on.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

`verify_and_diff_edits()` runs entirely on ai-master. It:

1. Copies the repository into a temporary directory (`/tmp/raphael_surgery_*`).
2. Applies edits using **whitespace-tolerant span matching** and automatic indentation alignment.
3. Re-POSTs the patched tree to `orin-nano:8003/map` for a second AST pass.
4. **Rejects** any patch that introduces a `PYTHON_SYNTAX_ERROR` and reports any broken HTML/JS/FastAPI contracts.
5. Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

This sandbox step guarantees that no syntactically broken or contract-violating code ever reaches the live repository.

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

Raphael renders the unified diff in the web UI with two buttons: **Approve & Apply Patch** and **Discard**. The approval action hits `POST /api/approve-patch`. Live repository files are **only** updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading so the running service picks up changes immediately.

---

## How It Is Deployed and Wired Together

### Deployment via Ansible

The `ai-master.yml` playbook handles all provisioning on ai-master:

| Task | Detail |
|------|--------|
| System packages | `ansible`, `git`, `jq`, `python3-venv` via `apt` |
| Directory structure | `~/lab-runner/`, `~/lab-runner/tools/`, `~/.config/systemd/user/` |
| Python venv | `~/lab-runner/.venv` with `openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs` |
| Shell aliases | `lab` → `runner.py`, `lab-tool` → `make_tool.py` |
| Systemd linger | `loginctl enable-linger maynard` so user services survive reboots |
| Systemd unit | `raphael.service` (user scope) |

### Systemd Unit (`raphael.service`)

The service runs as user `maynard` under systemd user scope:

```ini
[Service]
WorkingDirectory=/home/maynard/lab-runner
Environment="THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json"
ExecStart=/home/maynard/lab-runner/.venv/bin/uvicorn web:app --host 127.0.0.1 --port 8090
Restart=always
RestartSec=3
```

Key details: uvicorn binds to `127.0.0.1:8090` (localhost only), the service auto-restarts on failure with a 3-second delay, and chat thread state persists to `/mnt/raphael-state/chat_threads.json`.

### Data Flow Summary

```
User task
  │
  ▼
ai-master (scout_and_surgery.py)
  │
  ├─① tarball ──▶ orin-nano:8003 POST /map ──▶ AST map + spans
  │
  ├─② map + task ──▶ z170n:8080 (14B Scout) ──▶ minimal slices JSON
  │
  ├─③ slices + map ──▶ agx-orin:8080 (32B Surgeon) ──▶ search/replace edits
  │
  ├─④ sandbox copy + apply + re-verify ──▶ orin-nano:8003 ──▶ pass/fail
  │         │
  │         ▼
  │   .pending_tools/patch_<repo>_<timestamp>.json
  │
  └─⑤ web UI diff ──▶ Human clicks Approve ──▶ live files updated + hot-reload
```

Every stage is deterministic and auditable. The pipeline never writes to the live repository until Stage 5, and the sandbox in Stage 4 acts as a hard gate against syntax errors and broken contracts.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:58 PM EST.*
