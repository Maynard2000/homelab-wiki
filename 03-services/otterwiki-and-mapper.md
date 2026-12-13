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
- **SSH Access:** Pages are written via SSH using a dedicated key (`SSH_KEY_PATH`). The `wiki_write` tool base64-encodes Markdown content, pipes it over SSH, and commits changes with a message like `Raphael: update <page>`
- **Linting:** All pages pass through `lint_markdown` (minimum 10 characters) and `lint_wiki_path` (no spaces, valid relative path) before publication

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` using the stdlib `ast` module for extracting imports, classes, functions, and call graphs
- **Web Contract Map & Config Key Map:** Additional parsers that extract API contracts and configuration key references from source files
- **Ansible Playbook:** `~/homelab-iac/deploy_mapper.yml` handles deployment and systemd unit setup

### Curation Pipeline

The `curate_wiki` tool orchestrates automated wiki maintenance:

1. **Discovery:** Scans `homelab-iac` and `lab-runner` repos for changed files since the last recorded SHA, plus discovers project repos via `PROJECT.yaml` manifests under `SCAN_ROOTS`
2. **Synthesis:** Calls an LLM (preferring `agx-orin`, falling back to `z170n`) with file content and RAG context to generate structured Markdown
3. **Publication:** Writes pages via `wiki_write` over SSH to the OtterWiki Git repo
4. **State Tracking:** Persists curation state to `~/.cache/raphael_wiki_state.json`, tracking repo SHAs, pending files, and curated page history
5. **User-Aware Scheduling:** Pauses curation when the user is actively interacting with Raphael (checks `web.TASKS` and recent activity timestamps)

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol | Access |
|---------|------|----------|--------|
| OtterWiki | `8080` | HTTP | LAN / `wiki.home` |
| Raphael Mapper | `8003` | HTTP | Internal API |

Both services are registered in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot and are monitored as part of the homelab service inventory.

### Systemd Units

- **`otterwiki.service`** — Manages the OtterWiki web server process on port `8080`
- **`raphael-mapper.service`** — Manages the FastAPI mapper process on port `8003`, running as the `raphael` system user

Both units are set to `enabled` state, meaning they activate automatically at boot and restart on failure.

### Ansible Playbooks

- **Mapper Deployment:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, sets up the Python venv, creates the `raphael` system user, and installs the systemd unit
- **Wiki Deployment:** OtterWiki is managed through the standard Ansible service configuration in `profile_infra.yaml`

### SSH & Git Workflow

The `wiki_write` tool executes a remote command sequence over SSH:

```
mkdir -p $WIKI_REPO/$(dirname page) →
echo <base64> | base64 -d > $WIKI_REPO/page →
cd $WIKI_REPO && git add page && git commit
```

This ensures every wiki page is atomically written and version-controlled. The `curate_wiki` tool can also list remote pages via SSH (`find . -name '*.md'`) and update the wiki home page with a timestamped index of all curated subjects.

### Related Services on `orin-nano`

The mapper and wiki coexist with other Raphael services on the same host:

| Service | Port | Unit |
|---------|------|------|
| Raphael STT | `8001` | `raphael-stt` |
| Raphael RAG | `8002` | `raphael-rag` |
| Raphael Router | `8085` | `raphael-router.service` |
| Raphael TTS | `8880` | `raphael-tts.service` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code produced by parsing. Each node represents a construct (function, class, import), enabling programmatic analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs. Used here to expose `raphael-mapper` as a lightweight HTTP service. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt to ground responses in factual, up-to-date information. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts between projects. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution. Used by `wiki_write` to push Markdown pages to the OtterWiki server. |
| **systemd** | The init system and service manager on Linux. Units (`.service` files) define how daemons start, stop, and restart. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: the "Scout" phase uses `raphael-mapper` to cheaply inspect code structure, then the "Surgeon" phase makes targeted edits based on that intelligence. |
| **Web Contract Map** | A structured extraction of API endpoints, methods, and expected request/response shapes from source code, enabling automated integration testing. |
| **Config Key Map** | A structured extraction of configuration keys and their usage locations across a codebase, useful for auditing and refactoring. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. All writes go

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:54 AM EST.*
