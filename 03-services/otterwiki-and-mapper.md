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

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git HEAD` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` parses each `PROJECT.yaml` for page slugs, source files, and RAG queries. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks a healthy LLM endpoint (tries `ORIN_LLM_URL` first, falls back to `Z170N_LLM_URL`), reads source files (redacted, max 4500 chars), queries the RAG service for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across all pages.

State is persisted to `~/.cache/raphael_wiki_state.json`. The daemon respects a user-busy check (`is_user_busy`) to avoid competing with interactive sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper exposes a FastAPI endpoint on port `8003`. It parses Python source using the standard library `ast` module, extracting imports, classes, functions, and call relationships. Web Contract Maps and Config Key Maps provide structured views of API surfaces and configuration schemas respectively.

## Deployment & Wiring

### Ansible Playbooks

| Service | Playbook | Target |
|---------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

The mapper playbook (`~/homelab-iac/deploy_mapper.yml`) provisions the `/opt/raphael-mapper` directory, creates the `raphael` system user, sets up the Python virtual environment, and installs the systemd unit.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — runs OtterWiki on port `8080`, state `enabled`.
- **`raphael-mapper.service`** — runs the FastAPI app on port `8003`, state `enabled`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

OtterWiki is reachable at `http://wiki.home` (resolved via local DNS). The mapper is accessed internally by Raphael's tooling at `orin-nano:8003`.

### SSH Publishing Path

`wiki_write` connects to `orin-nano` using `SSH_KEY_PATH` and `SSH_USER` from config. It executes a remote shell command that:

1. Creates the target directory (`mkdir -p`).
2. Decodes base64 content into the Markdown file.
3. Stages and commits the change with a descriptive message (`Raphael: update <page>`).

The `curate_wiki` tool also uses SSH to list remote pages (`find . -name '*.md'`) for taxonomy optimization and pruning operations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks (YAML) describe desired state. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate an answer, improving accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on `orin-nano` or `z170n`) used to synthesize wiki content from source code. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" uses the mapper to gather structured code summaries cheaply; "Surgeon" applies targeted edits based on that intelligence. |
| **Web Contract Map** | A structured summary of an API's endpoints, methods, and expected payloads, extracted automatically from source. |
| **Config Key Map** | A structured inventory of configuration keys and their locations across a project's config files. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages; every write is a Git commit. |
| **`PROJECT.yaml`** | A manifest file in a project directory that declares which files and pages should be tracked for wiki curation. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:54 AM EST.*
