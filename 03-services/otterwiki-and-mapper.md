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

- **Commit detection:** `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` with a `PROJECT.yaml`. New commits produce a fingerprint; changed files are queued (up to 50 pending).
- **LLM selection:** `_pick_llm_url` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, choosing whichever is reachable.
- **RAG enrichment:** `query_rag` hits the RAG service (`raphael-rag`, port `8002`) for contextual retrieval before synthesis.
- **Publishing:** `wiki_write` base64-encodes Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **State:** persisted at `~/.cache/raphael_wiki_state.json` (pending files, last curated SHAs, pause flag).
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid clobbering during interactive sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper exposes FastAPI endpoints that accept a repo path and return structured JSON: imports, class/function signatures, call graphs, web contract maps (route → handler), and config key maps. It is stateless—no database, no caching layer—so it can be restarted or redeployed without data migration.

## Deployment & Wiring

### Systemd Units

Both services are managed by systemd on `orin-nano`:

```
otterwiki.service       → port 8080, enabled, running
raphael-mapper.service  → port 8003, enabled, running
```

### Ansible Playbooks

- **OtterWiki:** deployed via the main `homelab-iac` playbooks; the wiki repo is cloned to `WIKI_REPO` on the target host.
- **Raphael Mapper:** deployed via `~/homelab-iac/deploy_mapper.yml`, which creates the `raphael` system user, sets up the Python venv at `/opt/raphael-mapper`, and installs the systemd unit.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (resolved via local DNS). The mapper is internal-only, consumed by Raphael's tool layer.

### SSH Publishing Flow

`wiki_write` uses `run_wiki_ssh` with the configured `SSH_KEY_PATH` and `SSH_USER` to execute remote commands on `orin-nano`. The flow:

1. Lint and validate the page path and Markdown content (min 10 chars).
2. Base64-encode the content.
3. SSH into `orin-nano`, `mkdir -p` the directory, decode and write the file.
4. `git add` + `git commit` with message `Raphael: update <page>`.
5. Return the published URL.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM responses |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash used to detect new changes |
| **systemd** | Linux init system responsible for starting/stopping services at boot |
| **Ansible** | Declarative IT automation tool used to deploy and configure servers |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary mapping HTTP routes to their handler functions |
| **Config Key Map** | A structured summary of configuration keys and their locations in a codebase |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages |
| **PROJECT.yaml** | A manifest file in a repo that declares wiki pages, source files, and metadata for curation |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:57 AM EST.*
