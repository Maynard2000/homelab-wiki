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

The `curate_wiki` tool is the brain behind automated wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. Changed files are queued (up to 50 pending).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` (`~/` and `~/projects/`) for `PROJECT.yaml` manifests. Each manifest declares `pages` with slugs, titles, source files, and RAG queries. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health` on each. It reads source files (capped at 4,500 chars), queries the RAG service for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across pages. `_wiki_architect` can optimize taxonomy via `reorganize` action.

The daemon respects a user-busy check (`is_user_busy`): if Raphael is actively handling tasks or was active within the last 20 seconds, curation pauses to avoid resource contention. A work lock (`_WORK_LOCK`) prevents concurrent curation threads.

### Raphael Mapper — Parsers & Endpoints

`raphael-mapper` installs to `/opt/raphael-mapper` in an isolated Python `venv`. It runs under the unprivileged `raphael` system user (`nologin` shell). Supported parsers include:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Maps** — parses route definitions and API contracts.
- **Config Key Maps** — extracts configuration keys and their usage.

The service exposes its API on port `8003` and is queried by Raphael's Scout & Surgeon pipeline for structured code summaries.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

The mapper playbook (`~/homelab-iac/deploy_mapper.yml`) provisions the `/opt/raphael-mapper` directory, sets up the Python venv, creates the `raphael` system user, and installs the systemd unit.

### Systemd Units

Both services use standard systemd units:

- **`otterwiki.service`** — starts OtterWiki on port `8080`, enabled at boot.
- **`raphael-mapper.service`** — starts the FastAPI app on port `8003`, enabled at boot, runs as user `raphael`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

OtterWiki is accessible at `http://wiki.home` (resolved via local DNS). The mapper is queried internally by Raphael's tool chain.

### SSH Publishing Path

`wiki_write` uses SSH key authentication (`SSH_KEY_PATH`) to connect as `SSH_USER@WIKI_HOST`. The remote command creates directories, decodes base64 content, writes the file, stages it with `git add`, and commits if there are staged changes. The operation has a 15-second timeout.

### State Management

Curation state persists in `~/.cache/raphael_wiki_state.json`, tracking:

- `repo_shas` — last-known HEAD per repository
- `pending_files` — queued files awaiting curation
- `last_curated` — timestamps of last curation per file
- `commit_fingerprint` — SHA1 of all HEADs combined, used to reset cycle counters
- `cycles_this_commit` — caps at 2 cycles per commit to prevent runaway loops

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **SHA** | Secure Hash Algorithm — a cryptographic hash used by Git to identify commits |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents to ground LLM responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable) |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **Scout & Surgeon** | Raphael's code-editing pipeline: Scout inspects code via mapper, Surgeon applies targeted edits |
| **Web Contract Map** | A structured summary of API routes, methods, and expected payloads |
| **Config Key Map** | A structured extraction of configuration keys and their locations in code |
| **`W

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:14 PM EST.*
