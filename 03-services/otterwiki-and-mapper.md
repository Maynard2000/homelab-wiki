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

The `curate_wiki` tool runs as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` reads `PROJECT.yaml` manifests to find page slugs, associated source files, and RAG queries for context retrieval.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `ORIN_LLM_URL` on `agx-orin`, falling back to `Z170N_LLM_URL`), reads source files via `read_safe` (max 4,500 chars, redacted), and queries the RAG service for relevant knowledge hits.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume status. The daemon respects a user-busy lock (`is_user_busy`) to avoid competing with interactive tasks.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install Dir | `/opt/raphael-mapper` (isolated `venv`) |
| System User | `raphael` (unprivileged, `nologin`) |
| Python Parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible Playbook | `deploy_mapper.yml` in `homelab-iac` |

The mapper exposes a FastAPI REST interface. Raphael sends a file path or repo reference; the mapper returns a structured summary (imports, classes, functions, call edges) in ~1.5k–3k tokens. Supported parsers include Python (via the `ast` module), with Web Contract Maps and Config Key Maps for other file types.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS/reverse-proxy. The mapper is consumed internally by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user.

Both are `enabled` and `running` per `profile_infra.yaml`.

### Ansible Playbooks

Deployment is automated from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the isolated Python venv, installs the `raphael` system user, and configures the systemd unit.
- OtterWiki is similarly managed through `homelab-iac` playbooks, with the Git-backed `WIKI_REPO` initialized on the target host.

### SSH & Wiki Write Path

The `wiki_write` tool connects to `orin-nano` using `SSH_KEY_PATH` and `SSH_USER` (configured in `config.py`). It executes a remote command that creates directories, decodes base64 content, and commits to the wiki repo—all within a 15-second timeout. The `curate_wiki` daemon uses the same SSH path for listing remote pages and publishing updates.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **FastAPI** | A modern Python web framework for building REST APIs with async support |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents to ground LLM responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote command execution protocol |
| **systemd** | Linux init system that manages service lifecycle (start, stop, restart) |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (analyze via mapper) then Surgeon (make targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their signatures |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages |
| **PROJECT.yaml** | A manifest file in a project repo declaring wiki page slugs, source files, and RAG queries for curation |
| **base64** | A binary-to-text encoding scheme used to safely transfer file content over SSH |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:33 AM EST.*
