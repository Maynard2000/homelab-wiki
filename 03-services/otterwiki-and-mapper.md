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

The `curate_wiki` tool runs as a background daemon on the lab-runner host. Its workflow:

1. **Commit Detection** — `_refresh_pending_commits` polls `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **LLM Synthesis** — `_wiki_planner` selects an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`), queries the RAG service for context, reads source files (up to 4,500 chars each, redacted), and generates structured Markdown.
3. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **State Tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume status. The daemon respects a user-busy check (`is_user_busy`) to avoid competing with interactive tasks.

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It exposes a FastAPI app with the following parser modules:

| Parser | Module | Extracts |
|--------|--------|----------|
| Python | `parsers/py_parser.py` | AST: imports, classes, functions, call graphs |
| Web Contracts | (contract map) | Route definitions, request/response shapes |
| Config Keys | (config map) | Key-value config structures |

The service is stateless—each request parses the target repo on the fly and returns structured JSON. No database or persistent cache is required.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `~/homelab-iac/deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

The mapper playbook provisions the `raphael` system user, creates `/opt/raphael-mapper`, sets up the `venv`, installs dependencies, and enables `raphael-mapper.service`.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — Runs the OtterWiki application on port `8080`. State: `enabled`, `running`.
- **`raphael-mapper.service`** — Runs the FastAPI app (via uvicorn) on port `8003`. State: `enabled`, `running`.

### Network & Access

- **OtterWiki** is reachable at `http://wiki.home:8080` (typically reverse-proxied to `wiki.home` on port 80).
- **Raphael Mapper** is reachable at `http://orin-nano:8003` for internal API calls from the lab-runner.
- SSH access for wiki writes uses key-based authentication (`SSH_KEY_PATH`) with `BatchMode=yes` and a 5-second connect timeout.

### Port Map (orin-nano Services)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki UI & Git backend |
| Raphael Mapper | `8003` | AST/contract parsing API |
| Raphael RAG | `8002` | Retrieval-augmented search |
| Raphael STT | `8001` | Speech-to-text |
| Raphael Router | `8085` | Request routing |
| Qdrant | `6333` | Vector database |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source code |
| **SSH** | Secure Shell — encrypted remote-access protocol used for wiki writes |
| **venv** | Python Virtual Environment — an isolated directory with its own Python packages |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable on boot) |
| **Ansible** | Declarative automation tool used to provision and configure servers |
| **FastAPI** | A modern Python web framework for building APIs, used by raphael-mapper |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of HTTP routes, methods, and request/response schemas |
| **Config Key Map** | A structured extraction of configuration key-value pairs from source files |
| **WIKI_REPO** | The Git repository path on orin-nano where OtterWiki stores all Markdown pages |
| **PROJECT.yaml** | A manifest file in a repo that declares wiki page slugs, source files, and RAG queries for automated curation |
| **SCAN_ROOTS** | Directories the curation daemon scans for repos containing `PROJECT.yaml` |
| **base64** | A binary-to-text encoding scheme used to safely transfer file content over SSH |

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:14 PM EST.*
