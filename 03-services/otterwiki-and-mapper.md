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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git HEAD` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest declares `pages` with slugs, titles, RAG queries, and source files.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) and queries RAG for context. Source files are read safely (redacted, truncated at 4,500 chars) and fed to the LLM for page generation.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across all pages. `_wiki_architect` can optimize taxonomy via `reorganize`.

State persists in `~/.cache/raphael_wiki_state.json`, tracking paused status, pending files, last-curated timestamps, and repo SHAs. A work lock (`_WORK_LOCK`) prevents concurrent curation, and `is_user_busy()` pauses curation when active tasks exist.

### Raphael Mapper — Parsers & Endpoints

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It exposes FastAPI endpoints for:

- **Python AST Parsing** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Maps** — documents API surface area.
- **Config Key Maps** — indexes configuration keys across files.

The mapper is stateless: each request parses the target repo on-the-fly and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

The mapper playbook provisions the `/opt/raphael-mapper` directory, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.

### Systemd Units

Both services use systemd for lifecycle management:

- **`otterwiki.service`** — starts OtterWiki on port `8080`, enabled at boot.
- **`raphael-mapper.service`** — starts the FastAPI app on port `8003`, enabled at boot.

### Network & SSH Wiring

Raphael's tools connect to OtterWiki via SSH using `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` from `config.py`. The `wiki_write` tool executes remote commands with a 15-second timeout. The `curate_wiki` tool lists remote pages via SSH with a 10-second timeout and `BatchMode=yes` to prevent interactive prompts.

The mapper is queried directly over HTTP at `192.168.1.116:8003`. The curation pipeline queries RAG at `RAG_URL` (port `8002`) for contextual retrieval during page synthesis.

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
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for the mapper's async, type-safe HTTP endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt to ground responses in real data. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: *Scout* uses the mapper to cheaply survey code structure, then *Surgeon* makes targeted edits with minimal context. |
| **systemd** | Linux init system and service manager; `.service` units define how daemons start, stop, and restart. |
| **SSH** | Secure Shell — encrypted remote-login protocol used here for secure file writes and command execution on `orin-nano`. |
| **Git SHA** | A unique hash identifying a specific commit in a Git repository; used to detect which files changed since the last curation cycle. |
| **Web Contract Map** | A structured summary of an API's endpoints, methods, and expected payloads — like a machine-readable API spec. |
| **Config Key Map** | An index of all configuration keys across a project, useful for auditing and refactoring settings. |
| **`nologin`** | A shell assigned to system accounts that prevents interactive login, enhancing

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:38 AM EST.*
