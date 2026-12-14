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

1. **Commit detection** — `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` that contains a `PROJECT.yaml`. Changed files are queued (capped at 50).
2. **Project discovery** — `_discover_project_repos` scans `~/` and `~/projects` for `PROJECT.yaml` manifests, extracting page slugs, titles, RAG queries, and associated source files. Archived projects are skipped.
3. **LLM synthesis** — `_wiki_planner` picks a healthy LLM endpoint (preferring `agx-orin`, falling back to `z170n`) and generates page content grounded in RAG hits and source files.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary and linkifies terms across pages.

State is persisted at `~/.cache/raphael_wiki_state.json`. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Deploy playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper exposes a FastAPI app. It supports Python AST parsing (extracting imports, classes, functions, and call graphs) and is designed to return compact structured summaries rather than raw file contents.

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
- **`raphael-mapper.service`** — manages the FastAPI app under the `raphael` system user from `/opt/raphael-mapper`.

Both are `enabled` at boot.

### Ansible Playbooks

Deployment is driven from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python `venv`, and installs the systemd unit.
- OtterWiki is similarly managed through `homelab-iac` playbooks (referenced in `profile_infra.yaml`).

### Wiki Write Flow

The `wiki_write` tool performs these steps over SSH:

1. Validates the page path (`lint_wiki_path`, no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content.
4. SSHes to `orin-nano` using `SSH_KEY_PATH` and `SSH_USER`.
5. Creates directories, writes the file, stages it, and commits (skipping if no diff).
6. Returns the published URL: `http://wiki.home/<page-slug>`.

### Curation State & Scheduling

The `curate_wiki` tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. It runs as a daemon (`_DAEMON_STARTED` flag), respects a `MAX_CYCLES_PER_COMMIT` limit of 2, and pauses when the user is active (detected via `web.TASKS` or a 20-second idle window).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying servers using YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given retrieved context (e.g., from a vector database) before generating a response. |
| **Scout & Surgeon** | Raphael's code-editing pattern: "Scout" queries the mapper for compact code summaries; "Surgeon" applies targeted edits based on those summaries. |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their signatures extracted from source code. |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults extracted from config files. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`PROJECT.yaml`** | A manifest file in a project directory that declares wiki page

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:10 AM EST.*
