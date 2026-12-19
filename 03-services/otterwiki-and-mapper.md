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

The `curate_wiki` tool orchestrates a multi-step pipeline:

1. **Commit detection** — `_refresh_pending_commits` compares `git_head` against stored SHAs for `homelab-iac`, `lab-runner`, and any discovered project repo (via `PROJECT.yaml` manifests under `SCAN_ROOTS`).
2. **File discovery** — `git_changed_files` lists files modified since the last known SHA (up to 15 commits back).
3. **LLM synthesis** — `_wiki_planner` picks an available LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL` via health-check), reads source files (capped at 4,500 chars), queries RAG for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the page, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary and linkifies terms across pages.

State is persisted at `~/.cache/raphael_wiki_state.json`. The curation loop respects a user-busy check (`is_user_busy`) and caps at `MAX_CYCLES_PER_COMMIT = 2` to avoid runaway loops.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless—it receives a repo path or URL, parses it, and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs `raphael-mapper` to `/opt/raphael-mapper` |
| `homelab-iac` (general) | `orin-nano` | Provisions OtterWiki and other services |

### Systemd Units

Both services run as systemd units on `orin-nano`:

- **`otterwiki.service`** — serves the wiki on port `8080`.
- **`raphael-mapper.service`** — runs the FastAPI app on port `8003` under the `raphael` system user.

Both are `enabled` at boot.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

OtterWiki is reachable at `http://wiki.home` (resolved via local DNS). The mapper is accessed internally by Raphael's tool chain—typically via `localhost:8003` or `192.168.1.116:8003`.

### SSH Publishing Path

`wiki_write` uses `run_wiki_ssh` with a dedicated SSH key (`SSH_KEY_PATH`) to connect as `SSH_USER@WIKI_HOST`. The remote command creates directories, decodes base64 content, and commits atomically. Timeout is 15 seconds.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **FastAPI** | A modern Python web framework for building APIs, used here for the mapper's HTTP interface |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM output |
| **LLM** | Large Language Model — the AI model that synthesizes wiki content from source code and context |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **systemd** | The init system and service manager on Linux; manages unit lifecycle (start, stop, enable) |
| **Ansible** | An automation tool for provisioning and configuration management using YAML playbooks |
| **SSH** | Secure Shell — encrypted protocol for remote command execution, used by `wiki_write` to publish pages |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their signatures extracted from source |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults across a project |
| **`PROJECT.yaml`** | A manifest file in a repo that declares wiki pages, source files, and metadata for curation |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`curate_wiki`** | The Raphael tool that automates wiki page discovery, synthesis, and publishing |
| **`wiki_write`** | The Raphael tool that creates or updates a single Markdown page via SSH and Git commit |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:38 PM EST.*
