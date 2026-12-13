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
- **SSH Access:** Pages are written via SSH using a dedicated key (`SSH_KEY_PATH`) to the `WIKI_HOST`. The `wiki_write` tool base64-encodes Markdown content, pipes it over SSH, and commits atomically with `git add` + `git commit`.
- **Curation Engine:** The `curate_wiki` tool runs as a background daemon. It tracks Git HEAD SHAs for `homelab-iac` and `lab-runner` repos, detects changed files, queries the RAG service for context, and synthesizes wiki pages via an LLM (preferring `agx-orin`, falling back to `z170n`). State persists at `~/.cache/raphael_wiki_state.json`.

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` using the stdlib `ast` module for extracting imports, classes, functions, and call graphs
- **Web Contract Map:** Parses web API contracts (routes, methods, payloads)
- **Config Key Map:** Extracts configuration keys and their usage across files
- **API:** FastAPI application exposed on port `8003`

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both services are detected as `running` in the infrastructure profile (`profile_infra.yaml`) and set to `state: enabled` for boot-time activation.

### Systemd Units

| Unit | State |
|------|-------|
| `otterwiki.service` | `enabled` |
| `raphael-mapper.service` | `enabled` |

Both units are managed by systemd and configured to start automatically on boot.

### Ansible Playbooks

- **Raphael Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`. The playbook handles venv creation, file sync to `/opt/raphael-mapper`, systemd unit installation, and service enablement.
- **OtterWiki:** Managed through the `homelab-iac` Ansible collection with its own playbook for installation and configuration.

### Wiki Curation Pipeline

The `curate_wiki` tool operates as a multi-action daemon:

1. **Discovery:** Scans `homelab-iac` and `lab-runner` repos for changed files since last known SHA. Also discovers project repos via `PROJECT.yaml` manifests under `SCAN_ROOTS`.
2. **Context Gathering:** Queries the RAG service (`raphael-rag` on port `8002`) for relevant knowledge hits.
3. **Synthesis:** Calls an LLM endpoint to generate structured Markdown content with required sections.
4. **Publishing:** Uses `wiki_write` to SSH into `orin-nano`, write the page, and commit to Git.
5. **State Management:** Tracks pending files (capped at 50), last curated timestamps, and repo SHAs in `~/.cache/raphael_wiki_state.json`. Supports `pause`, `resume`, `prune`, and `reorganize` actions.

The curation daemon respects user activity — it checks `web.TASKS` for active work and pauses if the user has been active within the last 20 seconds.

### Related Services on `orin-nano`

| Service | Port | Role |
|---------|------|------|
| `raphael-rag` | `8002` | RAG search backend |
| `raphael-stt` | `8001` | Speech-to-text |
| `raphael-tts` | `8880` | Text-to-speech |
| `raphael-router` | `8085` | Request routing |
| `qdrant` | `6333` | Vector database |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code produced by parsing. Each node represents a construct (function, class, import), enabling programmatic analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are retrieved from a vector store and injected into an LLM prompt to ground responses in factual, domain-specific data. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation like AST, RAG, or SSH. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote command execution and file transfer. Used here to write wiki pages to `orin-nano`. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts between projects. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic documentation generation. |
| **systemd** | The init system and service manager on Linux. Units (`.service` files) define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuration management and application deployment, using YAML playbooks to describe desired system state. |
| **Scout & Surgeon** | Raphael's code-editing pipeline pattern: "Scout" uses `raphael-mapper` to cheaply inspect code structure, then "Surgeon" makes targeted edits based on that intelligence. |
| **Web Contract Map** | A structured representation of a web API's routes, HTTP methods, request/response shapes, extracted automatically from source code. |
| **Config Key Map** | An index of configuration keys and their usage locations across a codebase, enabling impact analysis when settings change. |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages, managed via SSH commits. |
| **SHA** | Secure Hash Algorithm — here refers

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:21 PM EST.*
