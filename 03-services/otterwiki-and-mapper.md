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

2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests. Each manifest declares a `slug`, `title`, `rag_query`, and a list of source `files` to read. Archived projects (`status: archived`) are skipped.

3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint (preferring `ORIN_LLM_URL` on `agx-orin`, falling back to `Z170N_LLM_URL` on `z170n`) by health-checking each. Source files are read via `read_safe` (capped at 4,500 chars, redacted), and RAG context is fetched from the `raphael-rag` service at `RAG_URL/search`.

4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`. The tool returns a URL like `http://wiki.home/<slug>`.

5. **Glossary & Cross-Links** — After publishing, `linkify_markdown` and `rebuild_glossary` (from `_wiki_glossary`) inject cross-reference anchors and maintain a glossary page automatically.

The curation loop respects a `MAX_CYCLES_PER_COMMIT` limit of 2 and pauses when the user is active (`is_user_busy` checks for in-flight web tasks or recent activity within 20 seconds).

### Raphael Mapper — Parsers & Endpoints

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It exposes a FastAPI application with the following parser modules:

| Parser | Module | Extracts |
|--------|--------|----------|
| Python | `parsers/py_parser.py` (stdlib `ast`) | Imports, classes, functions, call graphs |
| Web Contracts | Built-in | Route definitions, request/response schemas |
| Config Keys | Built-in | Key-value config structures |

The service is stateless—each request parses the target repository on the fly and returns a structured summary. No database or persistent cache is required.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `~/homelab-iac/deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

### Systemd Units

Both services use systemd units configured as `enabled` so they start automatically on boot:

- **`otterwiki.service`** — serves the wiki on port `8080`.
- **`raphael-mapper.service`** — serves the FastAPI app on port `8003`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (used by curation) |
| Raphael Router | `8085` | HTTP |

### SSH & Git Integration

`wiki_write` connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. The remote command creates directories, decodes the base64 payload, stages the file, and commits only if there is a diff (`git diff --cached --quiet`). This ensures no empty commits are created.

The `curate_wiki` tool also uses SSH to list remote pages (`_list_remote_pages`) so it can reconcile local state with what's published.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic OpenAPI docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — here, the short hash identifying a specific Git commit (e.g., `a1b2c3d`). |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt to ground responses. |
| **LLM** | Large Language Model — the AI model (e.g., running on `agx-orin` or `z170n`) used to synthesize wiki content from source files. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: the "Scout" phase uses `raphael-mapper` to cheaply survey code structure, then the "Surgeon" phase makes targeted edits. |
| **Web Contract Map** |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:27 AM EST.*
