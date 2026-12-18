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

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. New commits produce a list of changed files queued as `pending_files` (capped at 50).

2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `*/PROJECT.yaml` manifests. Each manifest declares a `slug`, `title`, `rag_query`, and list of `files` to read. Archived projects (`status: archived`) are skipped.

3. **LLM Synthesis** — `_wiki_planner.py` selects an LLM endpoint by health-checking `ORIN_LLM_URL` (agx-orin) then `Z170N_LLM_URL` (z170n), falling back to agx-orin. It reads source files (up to 4,500 chars each, redacted via `_exec.redact_text`), queries the RAG service for context, and generates Markdown.

4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`. The tool enforces a minimum of 10 characters and validates the page path via `lint_wiki_path`.

5. **Glossary & Cross-Links** — After publishing, `_wiki_glossary.linkify_markdown` and `rebuild_glossary` add cross-links and maintain a glossary page.

The curation loop is rate-limited: `MAX_CYCLES_PER_COMMIT = 2`, and `is_user_busy()` pauses curation when active web tasks exist or the user was active within the last 20 seconds.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing (extracting classes, functions, imports, and call graphs) and is designed to be extended with additional parsers for web contracts and config key maps.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on `orin-nano`'s LAN address `192.168.1.116`. OtterWiki is fronted at `http://wiki.home` via DNS.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start on boot. The mapper runs under the unprivileged `raphael` system account.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — Provisions `/opt/raphael-mapper`, creates the `venv`, installs dependencies, and configures the systemd unit.
- OtterWiki is similarly deployed via an Ansible playbook in `homelab-iac`.

### SSH & Wiki Write Path

`wiki_write` connects to `orin-nano` using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. It executes a remote command that creates the target directory, decodes the base64 payload, stages the file, and commits it—only if `git diff --cached` shows changes. The SSH timeout is 15 seconds.

### State Management

Curation state persists in `~/.cache/raphael_wiki_state.json`, tracking `paused` status, `pending_files`, `last_curated` timestamps, a `cursor` for pagination, `repo_shas` for commit tracking, and a `commit_fingerprint` to detect new batches of changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's HTTP endpoints. |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management, used here to deploy services via YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store to provide context to an LLM. |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source code and RAG context. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structured code summaries; "Surgeon" applies targeted edits. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected request/response shapes in a web service. |
| **Config Key Map** | A structured summary of configuration keys and their values across a project's config files. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:54 PM EST.*
