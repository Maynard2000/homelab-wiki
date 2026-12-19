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

The `curate_wiki` tool orchestrates a multi-step loop:

1. **Commit detection** — `_refresh_pending_commits` compares `git_head` against stored SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` with a `PROJECT.yaml`. Changed files are queued (max 50).
2. **LLM synthesis** — `_wiki_planner` picks a healthy LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL` via `/health` probe), reads source files (up to 4,500 chars each), queries the RAG service (`raphael-rag` on port `8002`) for context, and generates Markdown.
3. **Publishing** — `wiki_write` base64-encodes the page, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary page; `_wiki_architect` optimizes taxonomy.

State persists in `~/.cache/raphael_wiki_state.json`. A work lock and user-busy check (`is_user_busy`) prevent curation from competing with active Raphael tasks.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless: each request parses the target repo in memory and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs venv, copies code, enables `raphael-mapper.service` |
| `homelab-iac` (general) | `orin-nano` | Provisions OtterWiki, systemd units, reverse-proxy config |

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — runs the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — runs the FastAPI app (via `uvicorn`) on port `8003` under the `raphael` system user.

Both are `enabled` at boot and verified `running` in the infrastructure profile.

### Port Map (orin-nano)

| Port | Service |
|------|---------|
| `8001` | `raphael-stt` |
| `8002` | `raphael-rag` |
| `8003` | `raphael-mapper` |
| `8080` | OtterWiki |
| `8085` | `raphael-router` |
| `8880` | `raphael-tts` |

### SSH & Wiki Write Path

`wiki_write` connects via SSH using `SSH_KEY_PATH` and `SSH_USER` to `WIKI_HOST`. The remote command creates directories, decodes base64 content, stages the file, and commits only if the diff is non-empty (`git diff --cached --quiet`). Timeout is 15 seconds.

### LLM Failover

`_wiki_planner._pick_llm_url` probes `ORIN_LLM_URL` (agx-orin) first, then `Z170N_LLM_URL` (z170n), using a 0.6-second timeout on the `/health` endpoint. If neither responds, it defaults to `ORIN_LLM_URL`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool that provisions and configures servers using YAML playbooks (e.g., `deploy_mapper.yml`). |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before generating a response. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (mapper) gathers structured code summaries cheaply; Surgeon applies targeted edits. |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages, providing version history. |
| **PROJECT.yaml** | A manifest file in a repo that declares wiki pages, source files, and metadata for automated curation. |
| **SSH** | Secure Shell — the encrypted protocol used by `wiki_write` to remotely write and commit files on `orin-nano`. |
| **base64** | A binary-to-text encoding scheme used to safely transfer Markdown content over SSH without shell-escaping issues. |
| **uvicorn** | An ASGI server that runs FastAPI applications; used internally by `raphael-mapper.service`. |
| **ASGI** | Asynchronous Server Gateway Interface — the async Python web server spec that FastAPI and uvicorn implement. |
| **Web Contract Map** | A structured summary

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:52 PM EST.*
