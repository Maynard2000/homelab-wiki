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

The `curate_wiki` tool orchestrates automatic wiki maintenance:

- **Commit detection:** `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
- **LLM selection:** `_pick_llm_url` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, choosing whichever is reachable.
- **RAG enrichment:** `query_rag` hits the RAG service (`raphael-rag`, port `8002`) for contextual retrieval before synthesis.
- **Publishing:** `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **State:** persisted to `~/.cache/raphael_wiki_state.json` (pending files, last curated SHAs, pause flag).

### Raphael Mapper — Deployment Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (`nologin`) |
| Ansible playbook | `deploy_mapper.yml` |
| Parsers | Python (`ast` stdlib), plus web/config |

The Python parser (`parsers/py_parser.py`) uses the stdlib `ast` module to extract imports, classes, functions, and call relationships without executing any code.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |
| Raphael RAG | `8002` | HTTP |

All services bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS/reverse-proxy. The mapper is consumed internally by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — starts on boot, serves the wiki on `:8080`.
- **`raphael-mapper.service`** — starts on boot, runs the FastAPI app on `:8003` under the unprivileged `raphael` user.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- `deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the venv, and installs the systemd unit.
- OtterWiki is similarly managed through `homelab-iac` playbooks (referenced in `profile_infra.yaml`).

### Wiki Write Flow (SSH)

The `wiki_write` tool executes a remote command over SSH:

1. `mkdir -p` for the target directory inside `WIKI_REPO`.
2. Decode base64 content and write the `.md` file.
3. `git add` + `git commit` (skipped if no diff).
4. Returns the public URL: `http://wiki.home/<slug>`.

Timeout is 15 seconds; SSH uses key-based auth (`SSH_KEY_PATH`, `SSH_USER`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without execution. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM responses. |
| **FastAPI** | A modern Python web framework for building APIs, used here for the mapper's HTTP interface. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management using YAML playbooks. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **Git** | Distributed version control system; here used to track every wiki page edit with full history. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: Scout (mapper queries for structure) then Surgeon (targeted edits). |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted by the mapper. |
| **Config Key Map** | A structured extraction of configuration keys and their locations across a project. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown pages. |
| **`PROJECT.yaml`** | A manifest file in a project directory that declares wiki page slugs, source files, and metadata for curation. |
| **`nologin`** | A shell that denies interactive login, used for service accounts that should never be accessed directly. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:56 PM EST.*
