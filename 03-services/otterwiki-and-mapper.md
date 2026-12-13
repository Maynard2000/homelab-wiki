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
- **SSH Access:** Pages are written via SSH using a dedicated key (`SSH_KEY_PATH`). The `wiki_write` tool base64-encodes Markdown content, pipes it over SSH, and commits atomically with `git add` + `git commit`
- **Curation Engine:** The `curate_wiki` tool runs as a background daemon. It tracks Git HEAD SHAs for `homelab-iac` and `lab-runner`, discovers changed files, queries the RAG service for context, and synthesizes wiki pages via LLM calls to `agx-orin` or `z170n`

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` uses the stdlib `ast` module to extract imports, classes, functions, and call graphs from `.py` files
- **Web Contract Map:** Parses web API contracts for cross-service dependency analysis
- **Config Key Map:** Extracts configuration key references across files

### Curation State

The `curate_wiki` daemon persists state to `~/.cache/raphael_wiki_state.json`, tracking:

- `iac_sha` / `runner_sha` — last processed Git HEAD per repo
- `pending_files` — up to 50 changed files awaiting curation
- `last_curated` — timestamp map of previously curated slugs
- `paused` — flag to halt/resume curation

The daemon respects user activity: if the user has active tasks or was active within the last 20 seconds, curation yields.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs `raphael-mapper` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring systemd activates them at boot.

### Systemd Units

Both services run as systemd units on `orin-nano`:

- **`otterwiki.service`** — listens on port `8080`, serves the wiki web interface
- **`raphael-mapper.service`** — listens on port `8003`, serves the FastAPI mapper endpoints

### Port Map (orin-nano)

| Service | Port | State |
|---------|------|-------|
| `raphael-stt` | `8001` | running |
| `raphael-rag` | `8002` | running |
| `raphael-mapper` | `8003` | running |
| `otterwiki` | `8080` | running |
| `raphael-router` | `8085` | running |

### Wiki Write Flow

1. `wiki_write` receives `page` (relative path) and `content` (Markdown)
2. Content is linted (minimum 10 chars), base64-encoded, and sent via SSH
3. Remote command creates directories, writes the file, and commits with message `Raphael: update <page>`
4. Returns confirmation: `Published <page> -> http://wiki.home/<page>`

### Wiki Curation Flow

1. `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any `PROJECT.yaml`-bearing repos for changed files since last known SHA
2. `_wiki_planner` queries RAG (`raphael-rag` on port `8002`) for contextual hits
3. LLM synthesizes page content (picks `agx-orin` or `z170n` based on health checks)
4. `wiki_write` publishes the page over SSH to `orin-nano`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate an answer |
| **FastAPI** | A modern Python web framework for building APIs, used here for `raphael-mapper`'s HTTP endpoints |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts |
| **SSH** | Secure Shell — encrypted protocol for remote command execution; used to write wiki pages to `orin-nano` |
| **systemd** | Linux init system and service manager; handles starting, stopping, and auto-restarting services at boot |
| **Ansible** | Infrastructure-as-code tool for automating server configuration and deployment via YAML playbooks |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout inspects code cheaply via AST maps, Surgeon makes targeted edits |
| **Web Contract Map** | A structured representation of API endpoints and their request/response shapes across services |
| **Config Key Map** | An index of configuration keys referenced across codebase files, enabling impact analysis |
| **WIKI_REPO** | The Git repository path on `orin-nano` where Markdown wiki pages are stored and version-controlled |
| **SHA** | Secure Hash Algorithm — here refers to a Git commit hash used to track which changes have been processed |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like AST, RAG, SSH defined in the Learning Corner |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:11 AM EST.*
