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

The `curate_wiki` tool orchestrates the full documentation lifecycle:

1. **Commit Detection** — `_refresh_pending_commits` polls `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git HEAD` SHAs against stored state and collects changed file paths into a pending queue (capped at 50).
2. **LLM Synthesis** — `_wiki_planner.py` selects an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`), reads source files (truncated at 4,500 chars), queries the RAG service for context, and generates structured Markdown.
3. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume flags. A work lock and user-busy check prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `deploy_mapper.yml` |

Supported parsers include a **Python parser** (`parsers/py_parser.py` via stdlib `ast`) that extracts classes, functions, imports, and call graphs. The service also produces **Web Contract Maps** and **Config Key Maps** for cross-referencing API endpoints and configuration keys across the codebase.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on the `192.168.1.0/24` LAN. OtterWiki is fronted by a reverse proxy at `wiki.home`.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start automatically on boot. The mapper runs under the unprivileged `raphael` system account.

### Ansible Playbooks

Deployment is driven from `homelab-iac`:

- **`deploy_mapper.yml`** — Creates `/opt/raphael-mapper`, sets up the Python venv, installs the `raphael` system user, and configures the systemd unit.
- OtterWiki is provisioned via its own playbook within `homelab-iac`, ensuring the Git-backed `WIKI_REPO` is initialized and the service is running.

### Wiki Write Flow (SSH)

`wiki_write` executes a remote shell command over SSH using a dedicated key (`SSH_KEY_PATH`). The command sequence:

1. `mkdir -p` for the target directory
2. Decode base64 content and write the `.md` file
3. `git add` and `git commit` with message `Raphael: update <page>`
4. Returns the public URL: `http://wiki.home/<page-path>`

Timeout is set to 15 seconds. The `lint_wiki_path` guard rejects invalid paths, and `lint_markdown` enforces a minimum of 10 characters before publishing.

### Curation Cycle Limits

The `curate_wiki` tool enforces `MAX_CYCLES_PER_COMMIT = 2`, meaning at most two synthesis passes occur per detected commit fingerprint. This prevents runaway LLM usage while still allowing refinement. The commit fingerprint is a SHA-1 hash of all repo HEAD SHAs concatenated, so any new push resets the cycle counter.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given retrieved context (from a vector store) before generating a response, improving factual accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on `agx-orin` or `z170n`) used to synthesize wiki content from source code. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool for configuration management and application deployment, used here via playbooks in `homelab-iac`. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution, used by `wiki_write` to push pages to `orin-nano`. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" uses the mapper to gather structured code summaries cheaply; "Surgeon" applies targeted edits based on that intelligence. |
| **Web Contract Map** | A structured summary of API endpoints (routes, methods, parameters) extracted from source code by the mapper. |
| **Config Key Map** | A structured summary of configuration keys and their locations, extracted across a codebase by the mapper. |
| **commit fingerprint** | A SHA-1 hash of all monitored repo HEAD SHAs, used to detect when new commits arrive

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:40 PM EST.*
