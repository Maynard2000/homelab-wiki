# OtterWiki & AST Repo Mapper

## Purpose & Architecture

OtterWiki and `raphael-mapper` are two complementary services on `orin-nano` that power the homelab's documentation pipeline and code-intelligence layer.

**OtterWiki** is a self-hosted, Git-backed Markdown wiki accessible at `http://wiki.home` on port `8080`. It serves as the single source of truth for homelab documentation. Pages live in a Git repository (`WIKI_REPO`) on the server, giving every edit a full version history. Raphael curates content automatically: the `curate_wiki` tool watches `homelab-iac` and `lab-runner` (plus any project with a `PROJECT.yaml`) for new commits, discovers changed files, synthesizes wiki pages via an LLM, and publishes them through `wiki_write` over SSH.

**`raphael-mapper`** is a stateless FastAPI microservice on port `8003` that parses source repositories on-the-fly into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps. It exists to support Raphael's **Scout & Surgeon** code-editing pipeline—instead of reading entire files into context, Raphael queries the mapper and receives structured summaries of imports, classes, functions, and call graphs in roughly 1.5k–3k tokens. This dramatically reduces context-window consumption during multi-file code analysis.

Both services run on `orin-nano` (`192.168.1.116`), are managed by systemd, and are deployed via Ansible playbooks from `homelab-iac`.

## Configuration & Components

### Service Inventory

| Service | Host (`IP`) | Port | Unit |
|---------|-------------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

Both units are set to `enabled` (start on boot) and confirmed `running` in the `profile_infra.yaml` detected-services list.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates automatic wiki maintenance:

- **Commit tracking:** `_refresh_pending_commits` records the HEAD SHA of each watched repo (`homelab-iac`, `lab-runner`, and any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). New commits since the last recorded SHA are queued as pending files (capped at 50).
- **LLM selection:** `_pick_llm_url` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), picking whichever responds first.
- **RAG enrichment:** `query_rag` hits the RAG service (`raphael-rag`, port `8002`) to pull relevant context for each page synthesis.
- **Publishing:** `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **State:** Persisted at `~/.cache/raphael_wiki_state.json`—tracks paused status, pending files, last-curated timestamps, and per-repo SHAs.
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid competing with interactive sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper exposes its parsers as FastAPI endpoints. The Python parser extracts imports, classes, functions, and call graphs. Additional parsers handle web contracts and config key maps, enabling Raphael to surgically edit code without loading full file contents.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is internal-only, consumed by Raphael's tool layer.

### Systemd Units

Both services use dedicated systemd units declared in `profile_infra.yaml`:

- **`otterwiki.service`** — state: `enabled`, detected: `running`
- **`raphael-mapper.service`** — state: `enabled`, detected: `running`

### Ansible Playbooks

Deployment is driven from `homelab-iac`:

- **Mapper:** `deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, installs the Python venv, and enables the systemd unit.
- **OtterWiki:** Managed via the same `homelab-iac` inventory; the `WIKI_REPO` path is referenced in `wiki_write.py` and `wiki_manage.py` for remote Git operations over SSH.

### Wiki Write Flow (SSH)

The `wiki_write` tool executes a single remote command chain:

1. `mkdir -p` the target directory inside `WIKI_REPO`
2. Decode base64 content and write the `.md` file
3. `git add` + `git commit` with message `Raphael: update <page>`

This runs via `run_wiki_ssh` with a 15-second timeout, using the configured `SSH_KEY_PATH` and `SSH_USER` from `config.py`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **FastAPI** | A modern Python web framework for building APIs, used here for the mapper's HTTP endpoints |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to enrich LLM prompts |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash used to track which changes are new |
| **systemd** | Linux init system responsible for starting/managing services at boot |
| **Ansible** | Declarative IT automation tool used to provision and configure servers |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **Scout & Surgeon** | Raphael's code-editing pattern: scout (map/analyze) then surgeon (targeted edit) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`SCAN_ROOTS`** | Directories (`~/`, `~/projects`) that `curate_wiki` scans for `PROJECT.yaml` manifests |
| **`PROJECT.yaml`** | A manifest file declaring a project's wiki pages, source files, and metadata |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:33 AM EST.*
