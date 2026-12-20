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

The `curate_wiki` tool orchestrates a multi-step pipeline:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest declares `pages` with slugs, titles, RAG queries, and source file lists.
3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL`) by health-checking `/health`, reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across all pages.

State is persisted at `~/.cache/raphael_wiki_state.json`. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user tasks.

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It supports:

- **Python parser** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — parses route definitions and API contracts.
- **Config Key Map** — extracts configuration keys and their usage sites.

The service exposes a FastAPI HTTP API on port `8003`. Raphael's Scout & Surgeon pipeline queries it for structured code summaries rather than raw file contents.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

The mapper playbook provisions the `/opt/raphael-mapper` directory, creates the `raphael` system user, sets up the Python `venv`, and installs the systemd unit.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — runs the OtterWiki server on port `8080`.
- **`raphael-mapper.service`** — runs the FastAPI app on port `8003` under the `raphael` user.

Both are `enabled` at boot and confirmed `running` in infrastructure profiling.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

OtterWiki is accessible at `http://wiki.home`. The mapper is queried internally by Raphael's tool chain. SSH access to `orin-nano` (using `SSH_KEY_PATH` and `SSH_USER`) is used by `wiki_write` and `curate_wiki` for remote file operations and Git commits.

### Key Environment Variables

- `WIKI_REPO` — filesystem path to the Git-backed wiki repository on `orin-nano`.
- `SSH_KEY_PATH`, `SSH_USER`, `WIKI_HOST` — credentials for remote wiki operations.
- `ORIN_NANO_HOST` — set to `192.168.1.116`.
- `MAPPER_PORT` — set to `8003`.
- `ORIN_LLM_URL`, `Z170N_LLM_URL` — LLM endpoints used by the curation pipeline.
- `RAG_URL` — RAG service endpoint for context retrieval during page synthesis.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis. |
| **FastAPI** | A modern Python web framework for building APIs, used here for the mapper's HTTP interface. |
| **venv** | Python virtual environment — an isolated directory for Python packages, keeping dependencies separate. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start/stop. |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before asking an LLM to generate a response. |
| **LLM** | Large Language Model — an AI model (e.g., GPT, Llama) used for text generation and synthesis. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structured code context; "Surgeon" makes targeted edits. |
| **Web Contract Map** | A structured summary of API routes, endpoints, and their expected inputs/outputs. |
| **Config Key Map** | A structured summary of configuration keys and where they are referenced in code. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **Git** | A distributed version control system; used here to track every wiki page edit with full history. |
| **slug**

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:44 PM EST.*
