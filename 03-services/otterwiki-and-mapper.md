# OtterWiki & AST Repo Mapper

## Purpose & Architecture

OtterWiki and `raphael-mapper` are two complementary services on `orin-nano` that power the homelab's documentation pipeline and code-intelligence layer.

**OtterWiki** is a self-hosted, Git-backed Markdown wiki accessible at `http://wiki.home` on port `8080`. It serves as the single source of truth for homelab documentation. Pages live in a Git repository (`WIKI_REPO`) on the server, giving every edit a full version history. Raphael curates content automatically: the `curate_wiki` tool watches `homelab-iac`, `lab-runner`, and any project with a `PROJECT.yaml` for new commits, discovers changed files, synthesizes wiki pages via an LLM, and publishes them through `wiki_write` over SSH.

**`raphael-mapper`** is a stateless FastAPI microservice on port `8003` that parses source repositories on-the-fly into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps. It exists to support Raphael's **Scout & Surgeon** code-editing pipeline—instead of reading entire files into context, Raphael queries the mapper and receives structured summaries of imports, classes, functions, and call graphs in roughly 1.5k–3k tokens. This dramatically reduces context-window consumption during multi-file code analysis.

Both services run on `orin-nano` (`192.168.1.116`), are managed by systemd, and are deployed via Ansible playbooks from `homelab-iac`.

## Configuration & Components

### Service Inventory

| Service | Host (`IP`) | Port | Unit |
|---------|-------------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

Both units are set to `enabled` (start on boot) and confirmed `running` in `profile_infra.yaml`.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates an automated documentation loop:

1. **Commit Detection** — `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. Changed files are queued (max 50 pending).
2. **LLM Synthesis** — `_wiki_planner.py` selects a healthy LLM endpoint (tries `ORIN_LLM_URL` then `Z170N_LLM_URL` via `/health`), reads source files (capped at 4 500 chars), queries RAG for context, and generates Markdown.
3. **Publishing** — `wiki_write` base64-encodes the page, SSHes into `orin-nano`, writes to `WIKI_REPO`, and commits as `Raphael <raphael@homelab.local>`.
4. **Guard Rails** — A `_WORK_LOCK` prevents concurrent runs. `is_user_busy()` pauses curation when active tasks exist or the user has been active within the last 20 seconds. State persists in `~/.cache/raphael_wiki_state.json`.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install Dir | `/opt/raphael-mapper` (isolated `venv`) |
| System User | `raphael` (unprivileged, `nologin`) |
| Python Parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract Maps | Web Contract Map, Config Key Map |

The mapper is intentionally stateless—each request parses the target repo fresh, returning structured JSON summaries rather than raw source.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs venv, copies code, enables `raphael-mapper.service` |
| `homelab-iac` (general) | `orin-nano` | Provisions OtterWiki and other services |

### Systemd Units

Both services use standard systemd units:

- **`otterwiki.service`** — runs the OtterWiki server on port `8080`.
- **`raphael-mapper.service`** — runs the FastAPI app on port `8003` under the `raphael` system user.

Both are `enabled` at boot.

### Port Map (orin-nano)

| Port | Service |
|------|---------|
| `8001` | `raphael-stt` |
| `8002` | `raphael-rag` |
| `8003` | `raphael-mapper` |
| `8080` | `otterwiki` |
| `8085` | `raphael-router` |
| `8880` | `raphael-tts` |

### SSH Publishing Flow

`wiki_write` connects via SSH using `SSH_KEY_PATH` and `SSH_USER@WIKI_HOST`. The remote command creates directories, decodes base64 content, stages the file, and commits only if `git diff --cached` shows changes—avoiding empty commits.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a structured tree representation of source code that tools can query without reading raw text. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to give an LLM better context before generating a response. |
| **LLM** | Large Language Model — the AI model (e.g., running on `orin-nano` or `z170n`) that synthesizes wiki content. |
| **systemd** | The init system on Linux that starts, stops, and monitors services; `enabled` means "start on boot." |
| **Ansible** | An automation tool that provisions servers declaratively via YAML playbooks. |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write files and run commands on `orin-nano`. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: *Scout* (map the codebase cheaply via the mapper) then *Surgeon* (make targeted edits with full context). |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads in a project. |
| **Config Key Map** | A structured summary of configuration keys and their locations across a project. |
| **`PROJECT.yaml`** | A manifest file in a repo that declares its wiki pages, source files, and domain—used by `curate_wiki` to auto-discover projects. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown pages. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:11 PM EST.*
