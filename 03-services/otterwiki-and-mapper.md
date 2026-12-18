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

The `curate_wiki` tool orchestrates automated wiki maintenance:

- **Commit detection:** `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any project under `SCAN_ROOTS` (`~/`, `~/projects`) that contains a `PROJECT.yaml`. Changed files are queued (up to 50 pending).
- **LLM selection:** `_pick_llm_url` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) health endpoints, choosing whichever is reachable.
- **RAG enrichment:** `query_rag` hits the RAG service (`raphael-rag`, port `8002`) for contextual retrieval before synthesis.
- **Publishing:** `wiki_write` base64-encodes Markdown content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **State:** Persisted at `~/.cache/raphael_wiki_state.json` (pending files, last curated SHAs, cursor position, pause flag).
- **User-awareness:** `is_user_busy()` checks active web tasks and recent activity to avoid clobbering concurrent edits.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper is stateless—no database, no persistent cache. Each request parses the target repo on the fly and returns structured JSON.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (resolved via local DNS). The mapper is accessed internally by Raphael's tool layer.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app on port `8003`, running as the `raphael` system user from `/opt/raphael-mapper`.

Both are `enabled` at boot and confirmed `running` in infrastructure profiling.

### Ansible Playbooks

Deployment is driven from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, installs the Python venv, and enables `raphael-mapper.service`.
- OtterWiki deployment follows the same Ansible pattern from `homelab-iac`.

### Wiki Write Flow (SSH)

The `wiki_write` tool executes this remote command sequence on `orin-nano`:

1. `mkdir -p` the target directory inside `WIKI_REPO`
2. Decode base64 content and write the `.md` file
3. `git add` the file
4. `git commit` with message `Raphael: update <page>` (skipped if no diff)

All operations run over SSH with a 15-second timeout, authenticated via `SSH_KEY_PATH`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground responses |
| **FastAPI** | A modern Python web framework for building APIs, used here for the mapper's HTTP interface |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **systemd** | The init system and service manager on Linux; manages unit lifecycle (start, stop, enable) |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash used to detect new changes since last scan |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **Scout & Surgeon** | Raphael's code-editing pipeline: Scout (mapper) inspects code cheaply, Surgeon makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their signatures extracted by the mapper |
| **Config Key Map** | A structured summary of configuration keys and values extracted from config files |
| **PROJECT.yaml** | A manifest file in a repo that declares wiki pages, source files, and metadata for curation |
| **SCAN_ROOTS** | Directories (`~/`, `~/projects`) searched for `PROJECT.yaml` manifests to auto-discover repos |
| **base64** | A binary-to-text encoding scheme used to safely transfer file content over SSH without escaping issues |

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:39 PM EST.*
