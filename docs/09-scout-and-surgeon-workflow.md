# Scout & Surgeon AST Code-Editing Workflow

## What Is Installed and Configured

The **Scout & Surgeon** pipeline is a multi-file, AI-assisted code-editing system that lets Raphael safely modify repositories (`~/lab-runner`, `~/homelab-iac`, and future edge/microcontroller repos) across a three-node GPU cluster. No file is ever touched on disk until a human explicitly approves the staged diff through the web UI.

Two Python modules implement the entire pipeline:

| Module | Location | Role |
|--------|----------|------|
| `scout_and_surgery.py` | `~/lab-runner/tools/` | Orchestrates the full 5-stage pipeline |
| `mapper_client.py` | `~/lab-runner/tools/` | Builds tarballs, extracts code slices, posts to the AST mapper |

These modules run inside the `lab-runner` Python virtual environment on **ai-master**, provisioned by the Ansible playbook `ai-master.yml`. That playbook installs core dependencies (`openai`, `fastapi`, `uvicorn`, `python-dotenv`, `ddgs`) into `~/lab-runner/.venv` and deploys a user-level systemd unit (`raphael.service`) that keeps the web runner alive on port **8090**.

---

## Cluster Nodes & Ports

| Node | Role in Pipeline | Model / Service |
|------|------------------|-----------------|
| `ai-master` (`192.168.1.102`) | Orchestrator, web UI, sandbox verification | Raphael web runner (uvicorn) |
| `orin-nano` (`192.168.1.116`) | AST mapper & contract verifier | Code parser / contract checker |
| `z170n` (`192.168.1.103`) | Scout (Tier-1 Tactician) | `Qwen2.5-Coder-14B` |
| `agx-orin` (`192.168.1.128`) | Surgeon (Tier-2 Editor) | `Qwen2.5-32B` |

**Port assignments:**

- `ai-master:8090` — Raphael web runner (FastAPI/uvicorn)
- `orin-nano:8003` — AST mapper & contract verifier
- `z170n:8080` — Scout inference endpoint
- `agx-orin:8080` — Surgeon inference endpoint

---

## What Each Component Does (Plain English)

### Stage 1 — Map (`orin-nano:8003`)

`mapper_client.build_repo_tarball()` packages the live working directory in memory, excluding `.git`, `venv`, `__pycache__`, and `*.log`, then streams it to `POST /map`. The `orin-nano` service returns a compact Markdown AST/Contract map plus structured line spans describing every function, class, and cross-file import.

### Stage 2 — Scout (`z170n:8080`)

The Scout (Tier-1 Tactician) receives the compact map and the user's task description. It identifies only the **minimal** target files and line ranges, returning a structured JSON response like:

```json
{"slices": [{"file": "web.py", "start_line": 10, "end_line": 45}]}
```

`mapper_client.slice_lines()` then extracts numbered code slices. When a file is ≤ 140 lines, the full file is returned to preserve surrounding block context.

### Stage 3 — Surgeon (`agx-orin:8080`)

The Surgeon (Tier-2 Editor) receives the Contract Map and exact code slices. It generates verbatim `search` / `replace` hunks:

```json
{"summary": "...", "edits": [...]}
```

A **1-shot automatic self-heal retry** fires if a search block fails to match on the first pass, giving the Surgeon a second chance to produce a correct hunk.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

`verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using whitespace-tolerant span matching with automatic indentation alignment, and re-POSTs the patched tree to `orin-nano:8003/map`. The system:

- **Rejects** any patch that introduces a `PYTHON_SYNTAX_ERROR`
- **Reports** any broken HTML/JS/FastAPI contracts
- **Writes** verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`). Live repository files are only updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

---

## How It Is Wired Together Under the Hood

### Data Flow

1. **Tarball → Map:** `mapper_client` builds an in-memory tarball and POSTs it to `orin-nano:8003/map`.
2. **Map → Scout:** The compact AST map is sent to `z170n:8080` with the user task; Scout returns minimal file/line slices.
3. **Slices → Surgeon:** Extracted code slices + contract map go to `agx-orin:8080`; Surgeon returns search/replace hunks.
4. **Hunks → Sandbox:** `ai-master` applies hunks in `/tmp/raphael_surgery_*`, re-verifies via `orin-nano:8003/map`, and writes the diff JSON to `.pending_tools/`.
5. **Diff → UI → Disk:** The web UI at `ai-master:8090` displays the diff; on approval, files are written and the registry hot-reloads.

### Deployment & Systemd

- **`raphael.service`** (user-level systemd unit on `ai-master`) runs `uvicorn web:app --host 0.0.0.0 --port 8090` inside `~/lab-runner/.venv`.
- The Ansible playbook `ai-master.yml` provisions the venv, installs dependencies, and enables the service.
- `orin-nano`, `z170n`, and `agx-orin` run their respective inference/mapper services independently; `scout_and_surgery.py` communicates with them over HTTP.

### Error Handling & Guardrails

- Consecutive tool parse/lint errors are capped at **2 retries** (commit `44e802c`).
- The orchestrator uses a **4-zone KV cache architecture** with thread lifecycle management and a context-aware `create_tool` gate (commit `350d283`).
- Defensive tool JSON/Markdown parsing with error recovery is built into the harness (commit `e81bcd5`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:53 AM EST.*
