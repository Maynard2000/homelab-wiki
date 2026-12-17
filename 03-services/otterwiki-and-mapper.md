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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle:

- **Commit Detection:** `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git HEAD` SHAs against stored state and collects changed files into a pending queue (capped at 50).
- **LLM Selection:** `_pick_llm_url` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), picking whichever responds first.
- **RAG Enrichment:** `query_rag` hits the RAG service (`raphael-rag`, port `8002`) to pull relevant context chunks before synthesis.
- **Publishing:** `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **State:** Persisted at `~/.cache/raphael_wiki_state.json`—tracks pending files, last curated timestamps, repo SHAs, and pause/resume flags.
- **User-Awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid clobbering work during interactive sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install Dir | `/opt/raphael-mapper` (isolated `venv`) |
| System User | `raphael` (unprivileged, `nologin`) |
| Python Parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible Playbook | `deploy_mapper.yml` in `homelab-iac` |

The mapper supports Python AST extraction (classes, functions, imports, call graphs) and is designed to be extended with additional parsers for other languages and web contract analysis.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (reverse-proxied or DNS-resolved). The mapper is internal-only, consumed by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) with `enabled` state for boot persistence. The mapper runs under the unprivileged `raphael` system account.

### Ansible & Playbooks

Deployment is managed through `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, sets up the Python venv, installs the `raphael-mapper.service` unit, and starts it.
- **OtterWiki** is similarly managed via Ansible from `homelab-iac`, ensuring reproducible infrastructure.

### Wiki Write Flow (SSH)

The `wiki_write` tool executes a remote command chain over SSH:

1. `mkdir -p` ensures the target directory exists in `WIKI_REPO`.
2. Base64-decoded content is written to the page path.
3. `git add` + `git commit` records the change with message `Raphael: update <page>`.
4. Returns the public URL: `http://wiki.home/<page-slug>`.

### Curate Wiki Actions

The `curate_wiki` tool supports multiple actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. It runs as a daemon (`_DAEMON_STARTED` flag) with thread-safe locking (`_WORK_LOCK`) and a max of 2 curation cycles per commit to prevent runaway loops.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context chunks before LLM synthesis |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote command execution protocol |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit |
| **HTTP** | HyperText Transfer Protocol — the protocol used to serve web pages and APIs |
| **FastAPI** | A modern Python web framework for building APIs |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable) |
| **Ansible** | Infrastructure-as-code tool for automating server provisioning |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout (analyze via mapper) then Surgeon (make targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **PROJECT.yaml** | A manifest file in a project directory that declares wiki page slugs, source files, and metadata for automated curation |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:18 AM EST.*
