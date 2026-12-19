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

The `curate_wiki` tool orchestrates a multi-stage pipeline:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml`. It compares `git_head` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` reads each `PROJECT.yaml` manifest, extracts page slugs, associated source files, and RAG queries. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health` on each. Source files are read via `read_safe` (redacted, truncated at 4500 chars) and enriched with RAG context from `raphael-rag` (port `8002`).
4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Post-Processing** — `_wiki_glossary` rebuilds a cross-linked glossary; `_wiki_architect` optimizes taxonomy; `_update_home` refreshes the wiki homepage with timestamps.

State persists in `~/.cache/raphael_wiki_state.json`. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user tasks.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |

The mapper exposes its API on port `8003`. It supports Python AST parsing and is designed to produce Web Contract Maps and Config Key Maps alongside structural code summaries.

## Deployment & Wiring

### Ansible Playbooks

- **Raphael Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`. The playbook provisions the `/opt/raphael-mapper` directory, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.
- **OtterWiki:** Managed through `homelab-iac` playbooks; the `otterwiki.service` unit is enabled and running.

### Systemd Units

Both services use standard systemd units:

- `otterwiki.service` — listens on `8080`, serves the Git-backed wiki.
- `raphael-mapper.service` — listens on `8003`, serves the FastAPI mapper.

Both are `enabled` at boot.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (used by curation) |

The curation pipeline communicates with `raphael-rag` on port `8002` for semantic search context and SSHes into `orin-nano` using `SSH_KEY_PATH` and `SSH_USER` from `config.py` to write wiki pages.

### SSH Publishing Flow

`wiki_write` constructs a remote command that:
1. Creates the target directory (`mkdir -p`)
2. Decodes and writes the base64-encoded Markdown
3. Configures git user identity
4. Stages and commits the change

This executes via `run_wiki_ssh` with a 15-second timeout.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's HTTP endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks are YAML files describing desired system state. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store to enrich LLM prompts with factual context. |
| **LLM** | Large Language Model — the AI model used to synthesize wiki page content from source code and context. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout (mapper) gathers structured code summaries cheaply; Surgeon applies targeted edits. |
| **Web Contract Map** | A structured summary of API endpoints, routes, and expected request/response shapes extracted from source code. |
| **Config Key Map** | A structured inventory of configuration keys and their values/defaults extracted from source code. |
| **Git-backed wiki** | A wiki where every page is a Markdown file in a Git repository, providing full version history and diff tracking. |
| **`PROJECT.yaml`** | A manifest file in a project directory that declares wiki page slugs, source files, and RAG queries for automated curation. |
| **`WIKI_REPO`** | The server-side Git repository directory where OtterWiki stores all Markdown pages. |
| **`nologin`** | A shell assigned to system accounts that prevents interactive login, used for the

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:51 AM EST.*
