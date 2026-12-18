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

The `curate_wiki` tool orchestrates a multi-step loop:

1. **Commit detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. New commits produce a list of changed files.
2. **Project discovery** — `_discover_project_repos` walks `SCAN_ROOTS` (`~/` and `~/projects/`), reads each `PROJECT.yaml`, and extracts page slugs, titles, RAG queries, and source file lists. Archived projects are skipped.
3. **LLM synthesis** — `_pick_llm_url` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), selecting whichever is reachable. The planner reads source files (up to 4,500 chars each, redacted via `_exec.redact_text`), queries the RAG service at `RAG_URL/search` for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `WIKI_HOST` as `SSH_USER`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across pages. `_wiki_architect` can optimize taxonomy via `optimize_taxonomy`.

State is persisted in `~/.cache/raphael_wiki_state.json` with fields: `paused`, `pending_files` (capped at 50), `last_curated`, `cursor`, `tracks`, and `repo_shas`. A fingerprint of all HEAD SHAs resets `cycles_this_commit` (max 2 per commit) to prevent runaway loops. The tool respects a user-busy check (`is_user_busy`) that pauses curation when active web tasks are running.

### Raphael Mapper — Parsers & Endpoints

| Parser | Source | Output |
|--------|--------|--------|
| Python | `parsers/py_parser.py` (stdlib `ast`) | Imports, classes, functions, call graph |
| Web Contract | Built-in | Route definitions, request/response shapes |
| Config Key Map | Built-in | Key-value config structures |

The mapper runs under an unprivileged system user `raphael` (`nologin` shell) in an isolated Python venv at `/opt/raphael-mapper`.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper systemd unit | `raphael-mapper.service` |
| Wiki systemd unit | `otterwiki.service` |
| Both units state | `enabled` + `running` |

### Network & Ports

- **OtterWiki** listens on port `8080`; accessible at `http://wiki.home`.
- **Raphael Mapper** listens on port `8003`; queried internally by Raphael's tool chain.
- SSH access for wiki writes uses `SSH_KEY_PATH` and `SSH_USER` from `config.py`, targeting `WIKI_HOST`.

### Related Services on `orin-nano`

| Service | Port | Unit |
|---------|------|------|
| Raphael RAG | `8002` | `raphael-rag` |
| Raphael Router | `8085` | `raphael-router.service` |
| Raphael TTS | `8880` | `raphael-tts.service` |
| Qdrant (vector DB) | `6333` | — |

The RAG service (`raphael-rag`, port `8002`) is a direct dependency of the wiki curation pipeline—`_wiki_planner` queries it for context retrieval during page synthesis.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's parsing endpoints. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate a response, improving accuracy. |
| **LLM** | Large Language Model — the AI model (hosted on agx-orin or z170n) that synthesizes wiki content from source files and RAG context. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: *Scout* uses the mapper to cheaply survey a codebase; *Surgeon* makes targeted edits based on that structured intelligence. |
| **Web Contract Map** | A structured summary of HTTP routes, methods, and request/response shapes extracted from a web application's source. |
| **Config Key Map** | A structured extraction of configuration key-value pairs from source files, useful for auditing settings across repos. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **HEAD SHA** | The unique hash identifying the latest commit on a Git branch; used to detect new changes since the last scan. |
| **SSH** | Secure Shell — the encrypted protocol used to remotely write

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:27 AM EST.*
