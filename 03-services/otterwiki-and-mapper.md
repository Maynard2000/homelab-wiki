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

The `curate_wiki` tool is the brain behind OtterWiki. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git HEAD` against stored SHAs and queues changed files (up to 50 pending).
2. **LLM Synthesis** — `_wiki_planner.py` picks a healthy LLM endpoint (preferring `agx-orin`, falling back to `z170n`), reads source files (capped at 4,500 chars), queries the RAG service for context, and generates structured Markdown.
3. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume status. The daemon respects a user-busy lock (`is_user_busy`) to avoid competing with interactive tasks.

Key configuration paths:

| Variable | Purpose |
|----------|---------|
| `WIKI_REPO` | Git repo path on `orin-nano` |
| `SSH_KEY_PATH` | Key for SSH access to wiki host |
| `SSH_USER` / `WIKI_HOST` | SSH credentials for remote writes |
| `SCAN_ROOTS` | Directories scanned for `PROJECT.yaml` |

### Raphael Mapper — Parsers & Deployment

The mapper runs under an isolated Python `venv` at `/opt/raphael-mapper`, owned by the unprivileged `raphael` system user (`nologin` shell). It exposes a FastAPI endpoint on port `8003` with the following parser modules:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — identifies API routes and contract definitions.
- **Config Key Map** — catalogs configuration keys across files.

The service is stateless: each request parses the target repository on-the-fly and returns structured JSON summaries.

## Deployment & Wiring

### Systemd & Ansible

| Component | Detail |
|-----------|--------|
| Mapper install dir | `/opt/raphael-mapper` (isolated `venv`) |
| Mapper systemd unit | `raphael-mapper.service` |
| Wiki systemd unit | `otterwiki.service` |
| Deploy playbook | `~/homelab-iac/deploy_mapper.yml` |
| System user | `raphael` (unprivileged, `nologin`) |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The Ansible playbook `deploy_mapper.yml` handles the full provisioning of the mapper: creating the system user, setting up the virtual environment, installing dependencies, and enabling the systemd unit.

### Network Topology

```
User / Raphael Agent
        │
        ├── HTTP :8080 ──► OtterWiki (read/write wiki pages)
        │                         │
        │                         └── SSH ──► WIKI_REPO (Git commits)
        │
        └── HTTP :8003 ──► Raphael Mapper (AST / contract queries)
```

Raphael's `wiki_write` tool communicates with OtterWiki's Git repo over SSH (not HTTP), using `run_wiki_ssh` with a 15-second timeout. The `curate_wiki` daemon also uses SSH to list remote pages via `find` commands. The mapper is queried directly over HTTP by the Scout & Surgeon pipeline during code-editing sessions.

### Wiki Write Flow

The `wiki_write` tool accepts `page` (relative path) and `content` (Markdown body). It validates the path via `lint_wiki_path`, lints the Markdown for minimum length (10 chars), base64-encodes the content, and executes a remote shell command that creates directories, writes the file, stages it, and commits if changes are detected. The final URL is returned as `http://wiki.home/<page-slug>`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for the mapper due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and dependencies, preventing conflicts with system packages. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks (`.yml`) describe desired server state. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given retrieved context (from a vector database) before generating a response, improving accuracy. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: "Scout" uses the mapper to understand code structure cheaply, then "Surgeon" makes targeted edits. |
| **Web Contract Map** | A structured summary of API routes, methods, and expected request/response shapes extracted from source code. |
| **Config Key Map** | A catalog of configuration keys (environment variables, settings) discovered across a project's files. |
| **`WIKI_REPO`** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages; every edit

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:40 AM EST.*
