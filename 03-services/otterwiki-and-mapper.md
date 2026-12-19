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

1. **Commit Detection** — `_refresh_pending_commits()` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. New commits produce a list of changed files queued as `pending_files` (capped at 50).

2. **Project Discovery** — `_discover_project_repos()` walks `SCAN_ROOTS` for `*/PROJECT.yaml` manifests. Each manifest declares a `slug`, `title`, `rag_query`, and source `files`. Archived projects are skipped.

3. **LLM Synthesis** — `_wiki_planner.py` selects an available LLM endpoint (preferring `ORIN_LLM_URL` on `agx-orin`, falling back to `Z170N_LLM_URL` on `z170n`) by health-checking `/health`. Source files are read via `read_safe()` (redacted, truncated at 4 500 chars), enriched with RAG context from `raphael-rag` (`/search`, top-5 hits), then synthesized into Markdown.

4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`. The tool returns a live URL like `http://wiki.home/<slug>`.

5. **Glossary & Cross-Links** — After publishing, `_wiki_glossary` rebuilds the glossary and `linkify_markdown` inserts cross-reference anchors across pages.

The pipeline respects a user-busy guard (`is_user_busy()`) that pauses curation when active web tasks are running or the user has been active within the last 20 seconds. State is persisted to `~/.cache/raphael_wiki_state.json` and supports `pause`, `resume`, and `prune` actions.

### Raphael Mapper — Parsers & Endpoints

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It exposes FastAPI endpoints that accept a repo path and return structured maps:

- **Python Parser** (`parsers/py_parser.py`, stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — maps API routes, request/response shapes.
- **Config Key Map** — catalogs configuration keys and their sources.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper system user | `raphael` (nologin) |
| Wiki systemd unit | `otterwiki.service` |
| Mapper systemd unit | `raphael-mapper.service` |

Both units are `enabled` and `running` per `profile_infra.yaml`. The Ansible playbook handles venv creation, file copy, and systemd unit registration for the mapper. OtterWiki is deployed separately via its own playbook in `homelab-iac`.

### Port Map (orin-nano)

| Service | Port |
|---------|------|
| OtterWiki | `8080` |
| Raphael Mapper | `8003` |
| Raphael RAG | `8002` |
| Raphael Router | `8085` |

### SSH & Wiki Write Path

`wiki_write` connects via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py` to `WIKI_HOST`. The remote command creates directories, decodes base64 content, stages the file, and commits—only if `git diff --cached` shows changes. This idempotent approach prevents empty commits.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and injects them into an LLM prompt for better-grounded answers. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `a1b2c3d`) uniquely identifying a point in a repo's history. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool that provisions and configures servers using declarative YAML playbooks. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: *Scout* uses the mapper to cheaply survey a codebase, then *Surgeon* makes targeted edits. |
| **Web Contract Map** | A structured summary of an API's routes, methods, and expected payloads—useful for understanding service interfaces without reading source. |
| **Config Key Map** | A catalog of configuration keys, their sources, and default values extracted from a project. |
| **`PROJECT.yaml`** | A manifest file in a repo that declares its wiki slug, title, relevant source files, and RAG query—used by `curate_wiki` for auto-discovery. |
| **`WIKI_REPO`** | The Git

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:51 AM EST.*
