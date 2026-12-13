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
- **SSH Access:** Pages are written remotely via SSH (`run_wiki_ssh`). The `wiki_write` tool base64-encodes Markdown content, pipes it to the remote host, and commits changes with `git add` / `git commit`
- **Curation Engine:** The `curate_wiki` tool tracks state in `~/.cache/raphael_wiki_state.json`, monitors Git HEADs across `homelab-iac` and `lab-runner` repos, and queues changed files for wiki synthesis

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** Runs as `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` uses the stdlib `ast` module to extract imports, classes, functions, and call graphs from Python source
- **Web Contract Map:** Parses web API contracts for cross-service dependency analysis
- **Config Key Map:** Extracts configuration key references across files
- **API Endpoint:** FastAPI app listening on port `8003`

## Deployment & Wiring

### Ansible & Systemd

Both services are declared in `profile_infra.yaml` and deployed via Ansible:

| Item | OtterWiki | Raphael Mapper |
|------|-----------|----------------|
| Playbook | Managed via infra profile | `deploy_mapper.yml` |
| State | `enabled` (boot-start) | `enabled` (boot-start) |
| Detected | `running` on `8080` | `running` on `8003` |

The `deploy_mapper.yml` playbook (`~/homelab-iac/deploy_mapper.yml`) handles venv creation, file sync, and systemd unit installation for `raphael-mapper`.

### Wiki Curation Pipeline

The `curate_wiki` tool operates as a background daemon with these stages:

1. **Discovery:** `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any `PROJECT.yaml`-bearing repos under `SCAN_ROOTS` (`~/` and `~/projects/`). It compares current `git HEAD` against stored SHAs and queues changed files (max 50).
2. **Planning:** `_wiki_planner.py` synthesizes subjects by reading source files (up to 4500 chars, redacted), querying the RAG service (`raphael-rag` on port `8002`), and selecting an available LLM endpoint (`agx-orin` or `z170n` via health check).
3. **Writing:** `wiki_write` validates the page path (`lint_wiki_path`), lints Markdown content (minimum 10 chars), base64-encodes it, and pushes via SSH to `WIKI_REPO` on `orin-nano`.
4. **State Management:** Progress is persisted in `~/.cache/raphael_wiki_state.json` with fields for `paused`, `repo_shas`, `pending_files`, `last_curated`, and `cursor`. The daemon respects a user-busy check (`is_user_busy`) to avoid competing with active tasks.

### Port Map (orin-nano Services)

| Service | Port | Role |
|---------|------|------|
| `raphael-stt` | `8001` | Speech-to-text |
| `raphael-rag` | `8002` | RAG search API |
| `raphael-mapper` | `8003` | AST & contract mapper |
| `raphael-router` | `8085` | Request routing |
| `otterwiki` | `8080` | Wiki web server |
| `raphael-tts` | `8880` | Text-to-speech |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code produced by parsing. Used here to extract functions, classes, and imports without reading full files. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are retrieved from a vector store and injected into an LLM prompt to ground responses in real data. |
| **SSH** | Secure Shell — encrypted remote-access protocol used to write wiki pages to `orin-nano`. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | Linux init system and service manager; handles starting, stopping, and auto-restarting services at boot. |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` to expose parsing endpoints. |
| **HEAD** | A Git pointer to the latest commit on the current branch; used to detect new changes since last scan. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout inspects code cheaply via AST maps, Surgeon applies targeted edits. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and payloads across services, enabling cross-service dependency analysis. |
| **Config Key Map** | An index of configuration keys referenced across source files, useful for auditing and refactoring. |
| **Ansible** | An automation tool for provisioning and configuring servers using YAML playbooks. |
| **nologin** | A shell (`/usr/sbin/nologin`) that denies interactive login, used for service accounts that should never be accessed directly. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:59 AM EST.*
