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

The `curate_wiki` tool orchestrates automated documentation through several stages:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It records the HEAD SHA per repo and diffs against the last known SHA to find changed files.
2. **Project Discovery** — `_discover_project_repos` reads `PROJECT.yaml` manifests to find pages, source files, and RAG queries for each project. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint (tries `ORIN_LLM_URL` first, falls back to `Z170N_LLM_URL`) and generates page content from source files and RAG hits.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, and a commit fingerprint. A lock (`_WORK_LOCK`) prevents concurrent curation cycles. The tool respects a user-busy check (`is_user_busy`) to avoid competing with active sessions.

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell).

| Parser | Source File | Extracts |
|--------|-------------|----------|
| Python | `parsers/py_parser.py` | AST via stdlib `ast` |
| Web Contracts | (contract map) | Route/endpoint maps |
| Config Keys | (config map) | Key-value structures |

The service exposes a FastAPI HTTP API on port `8003`. Raphael sends a repo path or file list; the mapper returns structured JSON summaries of imports, classes, functions, and call graphs.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | (managed in `homelab-iac`) | `orin-nano` |

The mapper playbook provisions the `/opt/raphael-mapper` directory, sets up the Python venv, creates the `raphael` system user, and installs the systemd unit.

### Systemd Units

Both services use standard systemd units:

- **`otterwiki.service`** — enabled, running on port `8080`
- **`raphael-mapper.service`** — enabled, running on port `8003`

### SSH & Wiki Publishing

`wiki_write` connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. The remote command sequence is:

1. `mkdir -p` the target directory inside `WIKI_REPO`
2. Decode base64 content and write the `.md` file
3. `git add` and `git commit` with message `Raphael: update <page>`

The `curate_wiki` tool also uses SSH to list remote pages (`find . -name '*.md'`) for cross-linking and taxonomy optimization.

### Port Map (orin-nano)

| Service | Port | State |
|---------|------|-------|
| OtterWiki | `8080` | running |
| Raphael Mapper | `8003` | running |
| Raphael RAG | `8002` | running |
| Raphael Router | `8085` | running |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents to ground LLM output |
| **LLM** | Large Language Model — the AI model used to synthesize wiki page content |
| **systemd** | The init system and service manager on Linux; manages unit lifecycle |
| **Ansible** | An automation tool for provisioning and configuration management |
| **Scout & Surgeon** | Raphael's code-editing pipeline: Scout (mapper) gathers structure, Surgeon makes targeted edits |
| **Web Contract Map** | A structured summary of API routes, methods, and endpoints in a codebase |
| **Config Key Map** | A structured extraction of configuration keys and their values |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores Markdown pages |
| **`PROJECT.yaml`** | A manifest file in a project directory that declares pages, source files, and metadata for wiki curation |
| **`nologin`** | A shell that denies login access, used for service accounts that shouldn't have interactive shells |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:02 AM EST.*
