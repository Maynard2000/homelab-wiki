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

### Raphael Mapper Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (`nologin`) |
| Deploy playbook | `deploy_mapper.yml` |
| Supported parsers | Python (`ast` stdlib) |

The mapper runs under an unprivileged system account (`raphael`, `nologin`) for security isolation. It lives in `/opt/raphael-mapper` with its own Python virtual environment, keeping dependencies self-contained.

### OtterWiki Curation Pipeline

The `curate_wiki` tool orchestrates automated documentation through several stages:

1. **Commit detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any `PROJECT.yaml`-bearing repo under `SCAN_ROOTS` (`~/`, `~/projects`). It compares `git HEAD` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **LLM synthesis** — `_wiki_planner.py` picks an available LLM endpoint (tries `ORIN_LLM_URL` first, falls back to `Z170N_LLM_URL`), reads source files (up to 4500 chars each), queries the RAG service for context, and generates Markdown.
3. **Publishing** — `wiki_write` base64-encodes the content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **State tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume status.

The pipeline respects user activity: `is_user_busy()` checks for active web tasks and pauses curation for 20 seconds after the last user interaction.

### Wiki Write Tool

`wiki_write` accepts `page` (relative path, no spaces) and `content` (Markdown, min 10 chars). It validates paths via `lint_wiki_path`, lints Markdown via `lint_markdown`, then executes a remote SSH command that creates directories, decodes the base64 payload, stages, and commits. The tool returns a confirmation URL like `http://wiki.home/<page-slug>`.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on `orin-nano`'s LAN IP (`192.168.1.116`). OtterWiki is fronted by a reverse proxy at `wiki.home`.

### Systemd Units

Both services use systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start on boot. The mapper runs as the `raphael` system user; OtterWiki runs under its own service account.

### Ansible Playbooks

- **Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`, which sets up `/opt/raphael-mapper`, creates the venv, installs the systemd unit, and starts the service.
- **OtterWiki:** Managed through `homelab-iac` playbooks (standard Ansible role pattern).

### Curation Triggers

The `curate_wiki` tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. It runs as a daemon (`_DAEMON_STARTED` flag) with a threading lock (`_WORK_LOCK`) to prevent concurrent curation cycles. Maximum 2 cycles per commit batch prevents runaway generation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **FastAPI** | A modern Python web framework for building APIs, used here for the mapper's HTTP interface |
| **RAG** | Retrieval-Augmented Generation — querying a vector store for relevant context before LLM generation |
| **LLM** | Large Language Model — the AI model that synthesizes wiki content from source code |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **systemd** | Linux init system that manages services (start/stop/enable on boot) |
| **SSH** | Secure Shell — encrypted remote access protocol used to write files to `orin-nano` |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit (e.g., `abc123f`) |
| **Scout & Surgeon** | Raphael's code-editing pattern: Scout (mapper) inspects code cheaply, Surgeon makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted by the mapper |
| **Config Key Map** | A structured summary of configuration keys and their values extracted from config files |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`SCAN_ROOTS`** | Directories (`~/`, `~/projects`) that `curate_wiki` scans for `PROJECT.yaml` manifests |
| **`PROJECT.yaml`** | A manifest file declaring a project's wiki pages, source files, and RAG queries |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:39 PM EST.*
