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
- **Python Parser:** `parsers/py_parser.py` using the stdlib `ast` module to extract imports, classes, functions, and call graphs
- **Contract Parsers:** Web Contract Map and Config Key Map parsers for non-Python project inspection
- **API:** FastAPI application exposed on port `8003`

### Curation Pipeline

The `curate_wiki` tool orchestrates automated wiki maintenance:

1. **Discovery:** Scans `homelab-iac` and `lab-runner` repos for changed files since the last recorded SHA, plus discovers project repos via `PROJECT.yaml` manifests under `SCAN_ROOTS`
2. **Synthesis:** Reads source files (up to 4500 chars), queries the RAG service for context, and calls an LLM (preferring `agx-orin`, falling back to `z170n`) to generate structured Markdown
3. **Publication:** Writes pages via `wiki_write` over SSH, commits to Git
4. **State Tracking:** Persists state to `~/.cache/raphael_wiki_state.json` including pending files, last curated timestamps, and repo SHAs
5. **User-Aware Scheduling:** Pauses curation when the user is actively interacting (checks `web.TASKS` and recent activity within a 20-second window)

## Deployment & Wiring

### Ansible & Systemd

Both services are declared in `profile_infra.yaml` and managed by Ansible:

| Item | OtterWiki | Raphael Mapper |
|------|-----------|----------------|
| Playbook | (infra profile) | `deploy_mapper.yml` |
| Unit file | `otterwiki.service` | `raphael-mapper.service` |
| State | `enabled` | `enabled` |
| Port | `8080` | `8003` |

The `deploy_mapper.yml` playbook lives at `~/homelab-iac/deploy_mapper.yml` and handles venv creation, file sync to `/opt/raphael-mapper`, and systemd unit installation.

### Port Map (orin-nano)

| Service | Port |
|---------|------|
| Raphael STT | `8001` |
| Raphael RAG | `8002` |
| Raphael Mapper | `8003` |
| OtterWiki | `8080` |
| Raphael Router | `8085` |
| Raphael TTS | `8880` |

### Wiki Write Flow

The `wiki_write` tool executes a single SSH command chain:

```
mkdir -p → base64 decode → git add → git commit
```

All operations run under `WIKI_REPO` with a 15-second timeout. The tool returns a confirmation string: `Published <page> -> http://wiki.home/<page>`.

### Curate Wiki Actions

The `curate_wiki` tool supports these actions:

- `curate` — discover and publish new/updated pages
- `status` — show current curation state
- `step` — process one subject at a time
- `reorganize` — restructure wiki taxonomy
- `pause` / `resume` — control automated curation
- `prune` — remove stale pages

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used to analyze code without executing it |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store to provide context to an LLM |
| **TLA** | Three-Letter Acronym — shorthand terms like AST, RAG, API used as compact labels |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **venv** | Python Virtual Environment — an isolated directory with its own Python packages, preventing dependency conflicts |
| **SHA** | Secure Hash Algorithm — a unique identifier (hex string) for a specific Git commit |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start/stop |
| **Ansible** | An automation tool that provisions and configures servers using YAML playbooks |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout inspects code via AST maps, Surgeon applies targeted edits |
| **Web Contract Map** | A structured representation of HTTP endpoints, methods, and expected request/response shapes in a project |
| **Config Key Map** | A structured extraction of configuration keys and their values from project config files |
| **WIKI_REPO** | The Git repository path on `orin-nano` where all Markdown wiki pages are stored and version-controlled |
| **nologin** | A shell (`/usr/sbin/nologin`) that denies interactive login, used for service accounts that should never be logged into directly |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:40 PM EST.*
