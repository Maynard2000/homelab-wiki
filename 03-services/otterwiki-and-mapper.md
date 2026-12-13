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
- **SSH Access:** Pages are written remotely via `wiki_write`, which SSHes into `orin-nano`, base64-encodes the Markdown body, writes it to the correct path under `WIKI_REPO`, and commits with the message `Raphael: update <page>`
- **Curation Engine:** The `curate_wiki` tool tracks pending file changes across `homelab-iac` and `lab-runner` repos (and any project with a `PROJECT.yaml` manifest), queries the RAG service for context, synthesizes pages via an LLM (preferring `agx-orin`, falling back to `z170n`), and publishes through `wiki_write`

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` using the stdlib `ast` module to extract imports, classes, functions, and call graphs
- **Web Contract Map:** Parses web API contracts for cross-service dependency awareness
- **Config Key Map:** Extracts configuration key references across files
- **Ansible Playbook:** `~/homelab-iac/deploy_mapper.yml` handles deployment and systemd unit setup

### Curation Pipeline Detail

The `curate_wiki` tool maintains state in `~/.cache/raphael_wiki_state.json`, tracking:

- **Repo SHAs** for `homelab-iac`, `lab-runner`, and discovered project repos
- **Pending files** (capped at 50) derived from `git log --name-only` since the last recorded SHA
- **Last curated** timestamps per subject to avoid redundant work
- **Pause/resume** control and a cursor for incremental processing

Discovery scans `SCAN_ROOTS` (`~/` and `~/projects`) for `PROJECT.yaml` manifests. Each manifest defines pages with slugs, titles, RAG queries, and source files. Archived projects are skipped.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol | State |
|---------|------|----------|-------|
| OtterWiki | `8080` | HTTP | enabled |
| Raphael Mapper | `8003` | HTTP | enabled |

Both services are declared in `profile_infra.yaml` under `orin-nano`'s managed services with `state: enabled`, ensuring they start at boot.

### Systemd Units

- **`otterwiki.service`** — runs the OtterWiki web server on port `8080`
- **`raphael-mapper.service`** — runs the FastAPI app on port `8003` from `/opt/raphael-mapper` under the `raphael` system user

Both units are set to `enabled` so they activate on boot and restart on failure.

### Ansible Playbooks

- **Mapper deployment:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, installs the Python venv, and registers the systemd unit
- **Wiki deployment:** OtterWiki is managed through the same `profile_infra.yaml` service declarations; the Ansible inventory ensures the service is present and running

### Wiki Write Flow

1. `wiki_write` receives a `page` path and `content` string
2. Input is validated via `lint_wiki_path` (no spaces) and `lint_markdown` (minimum 10 chars)
3. Content is base64-encoded and sent over SSH to `orin-nano`
4. Remote command creates the directory, writes the file, stages it, and commits if there's a diff
5. Returns confirmation: `Published <page> -> http://wiki.home/<slug>`

### Mapper API Flow

1. Raphael's Scout & Surgeon pipeline sends a repo path or file list to `raphael-mapper` on port `8003`
2. The FastAPI service parses Python files via `ast`, producing a compact AST summary
3. Response contains imports, class/function signatures, and call relationships
4. Raphael uses this structured output (~1.5k–3k tokens) instead of reading full source files

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used to analyze code without executing it |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before asking an LLM to answer, improving accuracy |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like AST, RAG, API |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **venv** | Python Virtual Environment — an isolated directory with its own Python packages, preventing dependency conflicts |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **systemd** | Linux init system that manages services, handles boot-time startup, and auto-restarts on failure |
| **Ansible** | Infrastructure-as-code tool that automates server provisioning and configuration via YAML playbooks |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout inspects code cheaply via AST maps, Surgeon makes targeted edits |
| **Web Contract Map** | A structured representation of API endpoints and their request/response shapes across services |
| **Config Key Map** | An index of configuration keys referenced across files, enabling impact analysis |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown pages |
| **`curate_wiki`** | Raphael's automated tool that discovers, synthesizes, and publishes wiki pages from Git changes and RAG context |
| **`wiki_write`** | The tool that publishes a single Markdown page to OtterWiki via SSH and Git commit |
| **`profile_infra.yaml`** | Ansible inventory file declaring which services run on each host, their ports, and desired

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:15 AM EST.*
