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
- **SSH Access:** Pages are written via `wiki_write`, which SSHes into `orin-nano`, base64-encodes the Markdown body, writes it to the correct path under `WIKI_REPO`, then stages and commits with `git add` / `git commit`
- **Curation Engine:** The `curate_wiki` tool runs as a background daemon. It tracks Git HEAD SHAs for `homelab-iac` and `lab-runner` (plus any project with a `PROJECT.yaml`), diffs recent commits, queries the RAG service for context, and synthesizes wiki pages via an LLM (preferring `agx-orin`, falling back to `z170n`)
- **State Tracking:** Curation state is persisted to `~/.cache/raphael_wiki_state.json`, including paused status, repo SHAs, pending file lists, and last-curated timestamps
- **User-Aware Scheduling:** The daemon checks `is_user_busy()` before running curation passes, deferring work when active web tasks are in progress or the user has been active within the last 20 seconds

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** Runs as `raphael`, an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` uses the stdlib `ast` module to extract imports, classes, functions, and call graphs from `.py` files
- **Web Contract Map:** Parses web API contracts for structured endpoint discovery
- **Config Key Map:** Extracts configuration key references across source files
- **API Interface:** FastAPI application served on port `8003`, accepting repository paths and returning structured AST/contract data

## Deployment & Wiring

### Ansible & Systemd

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The `raphael-mapper` is deployed via the playbook `~/homelab-iac/deploy_mapper.yml`.

| Item | OtterWiki | Raphael Mapper |
|------|-----------|----------------|
| Deploy method | Ansible playbook | `deploy_mapper.yml` |
| Systemd unit | `otterwiki.service` | `raphael-mapper.service` |
| State | `enabled` + `running` | `enabled` + `running` |
| Install path | Managed by OtterWiki | `/opt/raphael-mapper` |
| Runtime user | Service default | `raphael` (nologin) |

### Port Map (orin-nano)

The following ports are confirmed running on `orin-nano` (`192.168.1.116`) from `profile_infra.yaml`:

| Service | Port | Role |
|---------|------|------|
| `raphael-stt` | `8001` | Speech-to-text |
| `raphael-rag` | `8002` | RAG search API |
| `raphael-mapper` | `8003` | AST/contract mapper |
| `otterwiki` | `8080` | Wiki web server |
| `raphael-router` | `8085` | Request router |
| `raphael-tts` | `8880` | Text-to-speech |
| `qdrant` | `6333` | Vector database |
| `nfs-server` | `2049` | NFS file sharing |

### Wiki Write Pipeline

The `wiki_write` tool follows this flow:

1. **Validate** — `lint_wiki_path` checks the page slug; `lint_markdown` enforces a minimum of 10 characters
2. **Encode** — Markdown body is base64-encoded with a trailing newline
3. **Remote write** — SSH command creates parent directories (`mkdir -p`), decodes and writes the file, then runs `git add` and `git commit` (skipping commit if no staged diff)
4. **Confirm** — Returns the published URL at `http://wiki.home/<path>`

The `curate_wiki` daemon orchestrates discovery by scanning `SCAN_ROOTS` (`~/` and `~/projects`) for `PROJECT.yaml` manifests, computing Git diffs since the last recorded SHA, and querying the RAG service (`raphael-rag` on port `8002`) for supplementary context before LLM synthesis.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used to analyze code without reading raw text |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to answer, improving accuracy |
| **SSH** | Secure Shell — encrypted remote login protocol used here to write wiki pages to `orin-nano` |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit (e.g., `a1b2c3d`) |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **systemd** | The init system and service manager on Linux; units like `otterwiki.service` define how programs start and restart |
| **Ansible** | An automation tool for configuring servers; playbooks like `deploy_mapper.yml` install and manage services |
| **NFS** | Network File System — a protocol for sharing files over a network (port `2049`) |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout inspects code via AST maps, Surgeon applies targeted edits |
| **Web Contract Map** | A structured summary of API endpoints and their signatures, extracted from source code |
| **Config Key Map** | An index of configuration keys referenced across a codebase, useful for auditing and refactoring |
| **Qdrant** | An

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:54 AM EST.*
