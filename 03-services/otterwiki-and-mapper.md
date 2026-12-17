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

The `curate_wiki` tool is the brain behind OtterWiki's content lifecycle. It operates as a background daemon with the following flow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. New commits produce a list of changed files queued as `pending_files` (capped at 50).

2. **LLM Synthesis** — For each pending file, `_wiki_planner.py` reads the source (up to 4,500 chars, redacted), queries the RAG service for context, and calls an LLM (preferring `agx-orin`, falling back to `z170n`) to generate a structured Markdown page.

3. **Publishing** — The `wiki_write` tool SSHes into `orin-nano`, base64-encodes the Markdown, writes it into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.

4. **Glossary & Cross-Links** — After publishing, `_wiki_glossary.py` rebuilds a glossary page and `linkify_markdown` inserts cross-reference anchors between pages.

The curation cycle is rate-limited to `MAX_CYCLES_PER_COMMIT = 2` and pauses when the user is active (`is_user_busy` checks for in-flight web tasks or recent activity within 20 seconds).

### Raphael Mapper — Parsers & Endpoints

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It exposes a FastAPI app with these parser modules:

| Parser | Module | Extracts |
|--------|--------|----------|
| Python | `parsers/py_parser.py` | AST: imports, classes, functions, call graphs |
| Web Contracts | (contract checker) | Route maps, API surface |
| Config Keys | (config map) | Key-value config structures |

The service is stateless—each request parses the target file or repo on the fly and returns structured JSON. No database or persistent cache is involved.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | (managed in `homelab-iac`) | `orin-nano` |

The mapper playbook provisions the `/opt/raphael-mapper` directory, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.

### Systemd Units

Both services use standard systemd units:

- **`otterwiki.service`** — runs the OtterWiki server on port `8080`, state `enabled`.
- **`raphael-mapper.service`** — runs the FastAPI app on port `8003`, state `enabled`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is accessed internally by Raphael's tool layer at `localhost:8003` on `orin-nano`.

### SSH Publishing Path

`wiki_write` uses `run_wiki_ssh` with the configured `SSH_KEY_PATH` and `SSH_USER` to connect to `WIKI_HOST`. The remote command creates directories, decodes base64 content, stages the file, and commits—only if `git diff --cached` shows changes. Timeout is 15 seconds.

### State & Caching

Curation state persists at `~/.cache/raphael_wiki_state.json`, tracking:

- `repo_shas` — last-known HEAD per repo
- `pending_files` — queued files awaiting synthesis
- `commit_fingerprint` — SHA1 of all HEADs combined, used to reset cycle counters
- `paused` — boolean flag for manual pause/resume

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context from a vector store before prompting an LLM |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source code |
| **FastAPI** | A modern Python web framework for building APIs with automatic docs and async support |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **systemd** | The init system and service manager on Linux; units define how services start/stop |
| **Ansible** | An automation tool for provisioning and configuring servers via YAML playbooks |
| **SSH** | Secure Shell — encrypted remote login protocol used for secure command execution |
| **SHA** | Secure Hash Algorithm — a cryptographic fingerprint; here used to detect new commits |
| **HEAD** | In Git, the pointer to the latest commit on the current branch |
| **Scout & Surgeon** | Raphael's code-editing pattern: Scout (mapper) gathers structure cheaply, Surgeon (LLM) makes targeted edits |
| **Web Contract Map** | A structured summary of an API's routes, methods, and expected payloads |
| **Config Key Map** | A structured extraction of configuration keys and their values from config files |
| **PROJECT.yaml** | A manifest file in a repo that declares wiki pages, source files, and metadata for curation |
|

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:55 PM EST.*
