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
- **Curation Engine:** The `curate_wiki` tool scans `homelab-iac` and `lab-runner` repos for changed files (via `git log` since last known SHA), queries the RAG service for context, synthesizes pages with an LLM, and publishes via `wiki_write`

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` using the stdlib `ast` module to extract imports, classes, functions, and call graphs from Python source
- **Web Contract Map:** Parses web API contracts for cross-service dependency analysis
- **Config Key Map:** Extracts configuration keys from source for infrastructure auditing
- **Ansible Playbook:** Deployed via `~/homelab-iac/deploy_mapper.yml`

### Curation Pipeline Detail

The `curate_wiki` tool maintains state in `~/.cache/raphael_wiki_state.json`, tracking:

- **`iac_sha` / `runner_sha`:** Last processed commit for each repo
- **`pending_files`:** Up to 50 changed files awaiting curation
- **`last_curated`:** Map of slugs to timestamps
- **`paused`:** Boolean to halt/resume curation

Discovery scans `SCAN_ROOTS` (`~/` and `~/projects`) for `PROJECT.yaml` manifests, extracting page slugs, RAG queries, and source file lists. The planner (`_wiki_planner.py`) picks an available LLM endpoint (`agx-orin` or `z170n`) by health-checking `/health` on each, then synthesizes content from source files (capped at 4,500 chars) and RAG hits (top-5 results, 1,200 chars each).

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol | State |
|---------|------|----------|-------|
| OtterWiki | `8080` | HTTP | enabled & running |
| Raphael Mapper | `8003` | HTTP | enabled & running |

Both services are declared in `profile_infra.yaml` under `orin-nano` with `state: enabled`, ensuring Ansible manages their lifecycle.

### Systemd Units

- **`otterwiki.service`:** Manages the OtterWiki web server process. Enabled at boot, auto-restarts on failure.
- **`raphael-mapper.service`:** Manages the FastAPI application. Runs as the `raphael` system user from `/opt/raphael-mapper`. Enabled at boot with auto-restart.

### Ansible Playbooks

- **`deploy_mapper.yml`:** Located at `~/homelab-iac/deploy_mapper.yml`. Deploys `raphael-mapper` to `orin-nano`, sets up the `venv`, installs the systemd unit, and enables the service.
- **`profile_infra.yaml`:** Declares both services with port, unit name, and desired state for idempotent infrastructure management.

### Wiki Write Flow

1. `wiki_write` receives a `page` path and `content` string
2. Content is linted (min 10 chars), base64-encoded, and sent via SSH
3. Remote command creates directories, writes the file, stages it, and commits with message `Raphael: update <page>`
4. Returns confirmation with the published URL at `http://wiki.home/<page>`

### SSH & Security

- SSH key path configured via `SSH_KEY_PATH` in `config.py`
- SSH user configured via `SSH_USER`
- Wiki host configured via `WIKI_HOST`
- Remote commands use `BatchMode=yes` and `ConnectTimeout=5` for non-interactive, fail-fast connections
- The `raphael` system user on `orin-nano` has `nologin` shell — no interactive access

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used to analyze code without executing it |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before generating an LLM response |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like AST, RAG, SSH |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **venv** | Python Virtual Environment — an isolated directory with its own Python packages |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit (e.g., `a1b2c3d`) |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **systemd** | Linux init system that manages services, handles boot-time startup and auto-restart |
| **Ansible** | Infrastructure-as-code tool for automating server configuration and deployment |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" inspects code via AST maps, "Surgeon" makes targeted edits |
| **Web Contract Map** | A structured representation of API endpoints and their request/response shapes |
| **Config Key Map** | An extracted inventory of configuration keys used across source files |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`curate_wiki`** | The automated tool that discovers, synthesizes, and publishes wiki pages from repo changes |
| **`wiki_write`** | The tool that creates or updates a single Markdown page in the wiki via SSH |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:37 AM EST.*
