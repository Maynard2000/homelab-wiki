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

Both units are set to `enabled` (start on boot) and confirmed `running` in the `profile_infra.yaml` detected-services list.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool is the brain behind automated documentation. It operates in several phases:

1. **Commit Discovery** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares the current `HEAD` SHA against the last-seen SHA stored in `~/.cache/raphael_wiki_state.json` and collects changed file paths.
2. **Project Manifest Parsing** — `_discover_project_repos` reads each `PROJECT.yaml` for page slugs, titles, RAG queries, and source file lists. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health` on each. It reads source files (up to 4,500 chars each), queries the RAG service (`raphael-rag` on port `8002`) for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across all pages. `_wiki_architect` can optimize taxonomy via `reorganize`.

State is persisted in `~/.cache/raphael_wiki_state.json` with fields: `paused`, `pending_files`, `last_curated`, `cursor`, `tracks`, and `repo_shas`. The tool respects a user-busy check (`is_user_busy`) and caps at `MAX_CYCLES_PER_COMMIT = 2` to avoid runaway loops.

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` installs to `/opt/raphael-mapper` inside an isolated Python `venv`. It runs under the unprivileged `raphael` system user (`nologin` shell). Supported parsers include:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call relationships.
- **Web Contract Maps** — parses route definitions and API contracts.
- **Config Key Maps** — extracts configuration keys and their usage.

The service is stateless: each request supplies a repo path or file content, and the mapper returns structured JSON summaries. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | managed via `homelab-iac` | `orin-nano` |

The mapper playbook (`~/homelab-iac/deploy_mapper.yml`) handles venv creation, file sync to `/opt/raphael-mapper`, and systemd unit installation.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — starts OtterWiki on port `8080`, state `enabled`.
- **`raphael-mapper.service`** — starts the FastAPI app on port `8003`, state `enabled`.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki UI & Git backend |
| Raphael Mapper | `8003` | AST / contract parsing |
| Raphael RAG | `8002` | Vector search (used by curation) |
| Raphael Router | `8085` | Request routing |

### SSH Publishing Flow

`wiki_write` connects via SSH using `SSH_KEY_PATH` and `SSH_USER` to `WIKI_HOST`. The remote command creates directories, decodes base64 content, stages the file, and commits. The `curate_wiki` tool also uses SSH to list remote pages (`find . -maxdepth 4 -name '*.md'`) for reconciliation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given retrieved context (from a vector store) before generating a response. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `a1b2c3d`) used to track which commits have already been processed. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An agentless automation tool for configuration management; playbooks (YAML) describe desired server state. |
| **Scout & Surgeon** | Raphael's code-editing pattern: "Scout" queries the mapper for a lightweight structural summary, then "Surgeon" makes targeted edits based on that summary. |
| **Web Contract Map** | A structured summary of an application's HTTP routes, methods, and expected request/response shapes. |
| **Config Key Map** | A structured extraction of configuration keys (env vars, YAML keys) and where they are referenced in code. |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:09 AM EST.*
