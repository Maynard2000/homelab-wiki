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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` (`~/` and `~/projects/`) for `PROJECT.yaml` manifests. Each manifest declares pages with slugs, titles, source files, and RAG queries. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks an LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health` on each. It reads source files (up to 4,500 chars, redacted), queries the RAG service for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and a commit fingerprint. The daemon respects a `MAX_CYCLES_PER_COMMIT` limit of 2 and pauses when the user is active (`is_user_busy`).

### Raphael Mapper — Parsers & Deployment

The mapper installs to `/opt/raphael-mapper` inside an isolated Python `venv`. It runs under the unprivileged `raphael` system user (`nologin` shell). Supported parsers include:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call relationships.
- **Web Contract Map** — parses route definitions and API contracts.
- **Config Key Map** — extracts configuration keys and their usage.

The Ansible playbook `~/homelab-iac/deploy_mapper.yml` handles full deployment.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol | Access |
|---------|------|----------|--------|
| OtterWiki | `8080` | HTTP | `http://wiki.home` |
| Raphael Mapper | `8003` | HTTP | Internal API |

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app on port `8003`, running as user `raphael`.

Both are `enabled` for automatic start on boot.

### Ansible Playbooks

- **Mapper deployment:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, sets up the venv, and configures the systemd unit.
- **Wiki curation:** Not Ansible-managed; runs as a Python daemon via `curate_wiki` with actions `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`.

### Wiki Write Flow

The `wiki_write` tool accepts `page` (relative path like `services/otterwiki.md`) and `content` (Markdown text, minimum 10 chars). It validates the path, lints the Markdown, base64-encodes the body, and executes a remote SSH command that creates directories, writes the file, and commits to Git. The published page is accessible at `http://wiki.home/<page-slug>`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and feeds them to an LLM for grounded answers. |
| **LLM** | Large Language Model — the AI model (hosted on `agx-orin` or `z170n`) used to synthesize wiki content from source code and RAG hits. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" uses the mapper to understand code structure cheaply; "Surgeon" makes targeted edits based on that intelligence. |
| **Web Contract Map** | A structured summary of API routes, methods, and expected request/response shapes extracted from source code. |
| **Config Key Map** | A structured inventory of configuration keys found across a project, useful for auditing and documentation. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks are YAML files describing desired system state. |
| **`PROJECT.yaml`** | A manifest file in a project directory declaring its wiki pages, source files, and RAG queries for automated curation. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown pages. |
| **`nologin`** | A shell that denies interactive login, used for service accounts that should never be accessed directly. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:51 AM EST.*
