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

1. **Commit detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files.
2. **Project discovery** — `_discover_project_repos` reads `PROJECT.yaml` manifests to map repos to wiki slugs, RAG queries, and source files. Archived projects are skipped.
3. **LLM synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) and generates page content from source files and RAG hits.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across pages.

State is persisted in `~/.cache/raphael_wiki_state.json`, tracking pending files, last-curated timestamps, and a commit fingerprint. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged system user `raphael` (shell: `nologin`). It supports:

- **Python parser** (`parsers/py_parser.py` via stdlib `ast`) — extracts classes, functions, imports, and call graphs.
- **Web Contract Map** — identifies API endpoints and contracts.
- **Config Key Map** — surfaces configuration keys across files.

The Ansible playbook `~/homelab-iac/deploy_mapper.yml` handles provisioning.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is accessed internally by Raphael's tools at `localhost:8003` on `orin-nano`.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — enabled, running.
- **`raphael-mapper.service`** — enabled, running. Runs as user `raphael` with `nologin` shell for security isolation.

### Ansible Playbooks

- **Mapper deployment:** `~/homelab-iac/deploy_mapper.yml` provisions the venv, copies source, and enables the systemd unit.
- **Wiki infrastructure:** managed through `homelab-iac` playbooks targeting `orin-nano`.

### SSH & Wiki Write Path

`wiki_write` uses `run_wiki_ssh` with a dedicated SSH key (`SSH_KEY_PATH`) and user (`SSH_USER`) to connect to `WIKI_HOST`. The remote command creates directories, decodes base64 content, stages the file, and commits—only if `git diff --cached` shows changes. Timeout is set to 15 seconds.

### Curation Triggers

`curate_wiki` supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. It runs as a daemon (`_DAEMON_STARTED` flag) and respects a `MAX_CYCLES_PER_COMMIT` limit of 2 to avoid runaway loops.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents to ground LLM output |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit |
| **systemd** | Linux init system that manages services (start, stop, enable on boot) |
| **Ansible** | IT automation tool used to deploy and configure servers via playbooks |
| **Scout & Surgeon** | Raphael's code-editing pipeline: Scout (mapper) inspects code cheaply, Surgeon makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints and their request/response contracts |
| **Config Key Map** | A structured inventory of configuration keys found across source files |
| **slug** | A URL-friendly identifier for a wiki page (e.g., `services/voice-stt-tts.md`) |
| **PROJECT.yaml** | A manifest file in a repo that declares wiki pages, source files, and metadata for curation |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:28 PM EST.*
