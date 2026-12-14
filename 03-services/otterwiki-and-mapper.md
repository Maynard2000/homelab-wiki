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

### Raphael Mapper Details

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-mapper` |
| Python environment | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |
| Port variable | `MAPPER_PORT="8003"` |
| Host variable | `ORIN_NANO_HOST="192.168.1.116"` |

The mapper supports multiple parsers. The Python parser (`parsers/py_parser.py`) uses the stdlib `ast` module to extract imports, classes, functions, and call relationships from `.py` files. Additional parsers handle web contract maps and config key maps.

### OtterWiki Curation Pipeline

The `curate_wiki` tool orchestrates automated wiki maintenance:

1. **Commit detection** — `_refresh_pending_commits` compares `git_head` SHAs against stored state in `~/.cache/raphael_wiki_state.json`. It scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`.
2. **Project discovery** — `_discover_project_repos` walks `SCAN_ROOTS` (`~/` and `~/projects`), reads each `PROJECT.yaml`, and extracts page slugs, titles, RAG queries, and source file lists. Archived projects are skipped.
3. **LLM synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) and generates page content from source files and RAG hits.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary` rebuilds glossary anchors and linkifies markdown after each curation cycle.

State is capped at 50 pending files and 2 cycles per commit to prevent runaway loops. The tool also respects user activity via `is_user_busy()`, pausing curation when the web UI has active tasks.

### Wiki Write Tool

`wiki_write` accepts `page` (relative path) and `content` (markdown text). It validates the path with `lint_wiki_path` (no spaces allowed), enforces a minimum 10-character body via `lint_markdown`, then executes a remote shell command over SSH with a 15-second timeout. The final URL is returned as `http://wiki.home/<path-without-.md>`.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on the `192.168.1.0/24` LAN. OtterWiki is exposed at the DNS name `wiki.home`.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` to start on boot. The mapper runs under the unprivileged `raphael` system user with a `nologin` shell, ensuring minimal attack surface.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **Mapper:** `deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the isolated venv, installs the systemd unit, and starts the service.
- **OtterWiki:** Deployed via its own playbook (referenced in `profile_infra.yaml` service inventory).

### SSH & Git Integration

The curation pipeline connects to `orin-nano` via SSH using a key at `SSH_KEY_PATH` with `BatchMode=yes` and a 5-second connect timeout. Remote commands operate within `WIKI_REPO`, performing `git add` and `git commit` to maintain full version history of every wiki page.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool for configuration management and application deployment using YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before asking an LLM to generate an answer, grounding output in real data. |
| **Scout & Surgeon** | Raphael's code-editing pattern: a lightweight "scout" phase (AST summaries via mapper) followed by a precise "surgeon" phase (targeted edits). |
| **`nologin`** | A shell (`/usr/sbin/nologin`) that denies interactive login, used for service accounts that should never be accessed directly. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown pages. |
| **`PROJECT.yaml`** | A manifest file in a project directory declaring wiki page slugs, source files, and metadata for automated curation. |
| **`curate_wiki`** | The automated tool that detects code changes, synthesizes wiki content via LLM, and publishes pages to OtterWiki. |
| **`wiki_write`** | The tool that

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:10 PM EST.*
