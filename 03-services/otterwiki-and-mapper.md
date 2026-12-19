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

The `curate_wiki` tool orchestrates a multi-stage pipeline:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **LLM Synthesis** — `_wiki_planner` picks a healthy LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL` via `/health` probe), reads source files (redacted, max 4 500 chars), queries the RAG service (`raphael-rag` on port `8002`) for context, and generates Markdown.
3. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across pages. `_wiki_architect` optimizes taxonomy via `load_manifest`.

State is persisted to `~/.cache/raphael_wiki_state.json`. The curation loop respects a user-busy guard (`is_user_busy`) and caps at `MAX_CYCLES_PER_COMMIT = 2` to avoid runaway generation.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper is **stateless**—it receives a repo path or file content, returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (used by curation) |

OtterWiki is reachable at `http://wiki.home` (resolved via local DNS/reverse-proxy). The mapper is accessed internally by Raphael's tool layer.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user on port `8003`.

Both are `enabled` at boot.

### Ansible Playbooks

Deployment is driven from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` user, sets up the Python venv, installs the systemd unit, and starts the service.
- OtterWiki is similarly managed through `homelab-iac` playbooks targeting `orin-nano`.

### SSH Publishing Path

`wiki_write` uses `run_wiki_ssh` with a dedicated SSH key (`SSH_KEY_PATH`) to connect as `SSH_USER@WIKI_HOST`. The remote command creates directories, decodes base64 content, stages the file, and commits—only if `git diff --cached` shows changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis. |
| **FastAPI** | A modern Python web framework for building APIs, used here for the mapper's HTTP interface. |
| **RAG** | Retrieval-Augmented Generation — querying a vector store for relevant context before LLM generation. |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit lifecycle (start, stop, enable). |
| **Ansible** | An automation tool for configuration management and application deployment via YAML playbooks. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (mapper) gathers structure cheaply, Surgeon makes targeted edits. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted from source. |
| **Config Key Map** | A structured summary of configuration keys, their sources, and default values. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`SCAN_ROOTS`** | Directories the curation pipeline watches for `PROJECT.yaml` manifests to discover new repos. |
| **`PROJECT.yaml`** | A manifest file in a repo declaring its wiki pages, source files, and RAG queries. |
| **`profile_infra.yaml`** | An inventory file in `homelab-iac` listing all services, ports, units, and their expected states. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:09 PM EST.*
