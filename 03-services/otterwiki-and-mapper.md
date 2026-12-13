# OtterWiki & AST Repo Mapper

## Purpose & Architecture

Two services power the homelab's knowledge and code-intelligence layers: **OtterWiki** serves as the human-readable documentation hub at `http://wiki.home`, while **`raphael-mapper`** is a stateless FastAPI microservice that parses source repositories into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps on the fly.

OtterWiki provides a version-controlled Markdown wiki that Raphael curates automatically. Pages are committed to a Git repository and served via OtterWiki's built-in web server. The `curate_wiki` tool discovers new subjects from Git diffs and RAG hits, synthesizes content using an LLM, and publishes pages via `wiki_write` over SSH.

`raphael-mapper` enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files. It parses Python source via the stdlib `ast` module, producing structured representations of imports, classes, functions, and call graphs. This dramatically reduces context-window consumption during code analysis tasks.

Both services run on `orin-nano` and are managed via Ansible playbooks with systemd units for automatic restart and boot-time activation.

## Configuration & Components

### Service Inventory

| Service | Host (`IP`) | Port | Unit |
|---------|-------------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

### OtterWiki Components

- **Web Interface:** Serves Markdown pages at `http://wiki.home` on port `8080`
- **Git Backend:** Pages stored in a Git repository (`WIKI_REPO`), committed with author `Raphael <raphael@homelab.local>`
- **SSH Access:** Pages are written remotely via `wiki_write`, which base64-encodes Markdown content, pipes it over SSH to `orin-nano`, and commits changes with `git add` / `git commit`
- **Curation Engine:** The `curate_wiki` tool runs as a background daemon. It tracks Git HEAD SHAs for `homelab-iac` and `lab-runner` repos, detects changed files, queries the RAG service for context, and synthesizes wiki pages via an LLM (preferring `agx-orin`, falling back to `z170n`)

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` using the stdlib `ast` module for extracting imports, classes, functions, and call graphs
- **Web Contract Map:** Parses web route definitions into structured contract representations
- **Config Key Map:** Extracts configuration keys and their usage across files
- **API:** FastAPI application served on port `8003`

## Deployment & Wiring

### Ansible & Systemd

Both services are declared in `profile_infra.yaml` and deployed via Ansible:

| Item | OtterWiki | Raphael Mapper |
|------|-----------|----------------|
| Playbook | (infra profile) | `deploy_mapper.yml` |
| State | `enabled` | `enabled` |
| Detected | `running` | `running` |

The `raphael-mapper` playbook lives at `~/homelab-iac/deploy_mapper.yml`. It provisions the `/opt/raphael-mapper` directory, creates the `raphael` system user, sets up the Python virtual environment, and installs the `raphael-mapper.service` systemd unit.

### Wiki Curation Pipeline

The `curate_wiki` tool operates as a periodic background process:

1. **Discovery:** `_refresh_pending_commits()` scans `homelab-iac`, `lab-runner`, and any project with a `PROJECT.yaml` manifest under `SCAN_ROOTS` (`~/` and `~/projects/`). It compares current `git HEAD` against stored SHAs to find changed files.
2. **Planning:** `_wiki_planner.py` reads changed files (up to 4500 chars each, redacted), queries the RAG service (`raphael-rag` on port `8002`) for context, and selects an available LLM endpoint.
3. **Synthesis:** An LLM generates Markdown content including a Learning Corner section with acronym definitions.
4. **Publishing:** `wiki_write` SSHes to `orin-nano`, writes the file into `WIKI_REPO`, and commits it. The page becomes live at `http://wiki.home/<slug>`.
5. **State Tracking:** A JSON state file at `~/.cache/raphael_wiki_state.json` tracks paused status, repo SHAs, pending files, and last-curated timestamps. The daemon yields when the user is active (checks `web.TASKS` and a 20-second idle window).

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki web UI |
| Raphael Mapper | `8003` | AST/contract API |
| Raphael RAG | `8002` | Vector search |
| Raphael Router | `8085` | Request routing |
| Raphael TTS | `8880` | Text-to-speech |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code produced by parsing. Each node represents a construct (function, class, import), enabling programmatic analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt to ground responses in factual, domain-specific data. |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like AST, RAG, or SSH used as compact references. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote command execution and file transfer. Used here to write wiki pages to `orin-nano`. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts between projects. |
| **systemd** | The init system and service manager on Linux. Units (`.service` files) define how daemons start, restart, and log. |
| **FastAPI** | A modern Python web framework for building APIs. Used by `raphael-mapper` to expose AST parsing endpoints. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: "Scout" inspects code structure via `raphael-mapper` to understand the project, then "Surgeon" makes targeted edits with full context awareness. |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all Markdown wiki pages. OtterWiki serves it; `wiki_write` commits to it. |
| **PROJECT.yaml** | A manifest file in project directories declaring metadata, wiki page slugs, and source files for automated curation. |
| **Web Contract Map** | A structured representation of HTTP routes, methods, and expected request/response shapes extracted from source code. |
| **Config Key Map** | An index of configuration keys and their locations across a codebase, enabling rapid lookup of settings usage. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:48 AM EST.*
