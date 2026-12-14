# OtterWiki & AST Repo Mapper

## Purpose & Architecture

OtterWiki and `raphael-mapper` are two complementary services on `orin-nano` that power the homelab's documentation pipeline and code-intelligence layer.

**OtterWiki** is a self-hosted, Git-backed Markdown wiki accessible at `http://wiki.home` on port `8080`. It serves as the single source of truth for homelab documentation. Pages live in a Git repository (`WIKI_REPO`) on the server, giving every edit a full version history. Raphael curates content automatically: the `curate_wiki` tool watches `homelab-iac` and `lab-runner` (plus any project with a `PROJECT.yaml`) for new commits, discovers changed files, synthesizes wiki pages via an LLM, and publishes them through `wiki_write` over SSH.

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

1. **Commit detection** — `_wiki_planner.py` tracks HEAD SHAs for `homelab-iac` (`IAC_DIR`) and `lab-runner` (`RUNNER_DIR`), plus any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. Changed files are collected via `git log --name-only` since the last known SHA.
2. **RAG enrichment** — Each changed file triggers a `query_rag()` call against the RAG service (`raphael-rag`, port `8002`) to pull relevant context snippets.
3. **LLM synthesis** — The planner picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/v1/health`. Source files are read (capped at 4,500 chars), redacted, and sent for page generation.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary.py` rebuilds a glossary and linkifies terms across pages after each curation cycle.

State is persisted in `~/.cache/raphael_wiki_state.json`, tracking pending files, last-curated timestamps, and a commit fingerprint. A lock (`_WORK_LOCK`) and user-busy check (`is_user_busy()`) prevent curation from competing with active user tasks.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (nologin) |
| Ansible playbook | `deploy_mapper.yml` |
| Python parser | `parsers/py_parser.py` (stdlib `ast`) |

The mapper exposes FastAPI endpoints that accept a repo path and return structured JSON: symbol tables, import graphs, and contract maps. It is entirely stateless—no database, no caching layer.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both are bound on `orin-nano` and reachable over the `192.168.1.0/24` LAN.

### Systemd Units

- **`otterwiki.service`** — enabled, running. Serves the wiki on port `8080`.
- **`raphael-mapper.service`** — enabled, running. Runs the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — Provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs dependencies, and enables the systemd unit.
- OtterWiki is similarly managed via playbooks in `homelab-iac`, with its Git repo initialized on the target host.

### SSH & Wiki Write Path

`wiki_write` connects via SSH using a dedicated key (`SSH_KEY_PATH`) to `SSH_USER@WIKI_HOST`. The remote command creates directories, decodes the base64 payload, stages the file, and commits—only if `git diff --cached` shows changes. This idempotent approach avoids empty commits.

### Curation Triggers

`curate_wiki` runs as a daemon (`_DAEMON_STARTED` flag) with a maximum of 2 cycles per commit fingerprint change. It respects a pause/resume state and prunes stale pending files beyond a 50-file cap.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before prompting an LLM |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **FastAPI** | A modern Python web framework for building APIs |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **systemd** | Linux init system that manages services (start, stop, enable on boot) |
| **Ansible** | Automation tool for configuring and deploying servers via YAML playbooks |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **SHA** | Secure Hash Algorithm — Git commit identifier (hex string) |
| **Scout & Surgeon** | Raphael's code-editing pattern: scout (mapper) gathers structure, surgeon (LLM) makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **WIKI_REPO** | The Git repository directory on `orin-nano` where OtterWiki stores Markdown pages |
| **PROJECT.yaml** | A manifest file in a repo that declares wiki pages, source files, and metadata for curation |
| **commit fingerprint** | A hash of all tracked repo HEADs used to detect when new commits warrant curation |

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:54 AM EST.*
