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

- **Commit detection:** `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a `pending_files` queue (capped at 50).
- **LLM selection:** `_pick_llm_url` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, choosing whichever is reachable.
- **RAG enrichment:** `query_rag` hits the RAG service (`raphael-rag`, port `8002`) for contextual retrieval before synthesis.
- **Publishing:** `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **State:** persisted to `~/.cache/raphael_wiki_state.json` (pending files, repo SHAs, pause flag).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper exposes its parsers as FastAPI endpoints. The Python parser extracts imports, classes, functions, and call relationships. Web Contract Maps and Config Key Maps provide additional structured views for non-Python assets.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |
| Raphael RAG | `8002` | HTTP |

All services bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS/reverse-proxy. The mapper is consumed internally by Raphael's tool layer.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user on port `8003`.

Both are `enabled` at boot and verified `running` in infrastructure profiling.

### Ansible Playbooks

Deployment is driven from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs the systemd unit, and starts the service.
- OtterWiki deployment follows the same Ansible-managed pattern from `homelab-iac`.

### Wiki Write Flow (SSH)

The `wiki_write` tool executes a remote command chain over SSH:

1. `mkdir -p` ensures the target directory exists in `WIKI_REPO`.
2. Base64-decoded content is written to the `.md` file.
3. `git add` + `git commit` records the change with message `Raphael: update <page>`.
4. Returns the published URL: `http://wiki.home/<page-slug>`.

The `curate_wiki` tool can also list remote pages via SSH (`find . -name '*.md'`) to reconcile local state against what's published.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write files and run Git commands on `orin-nano` |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable-on-boot) |
| **Ansible** | Declarative automation tool used to provision and configure servers via YAML playbooks |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (mapper queries for structure) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their signatures extracted by the mapper |
| **Config Key Map** | A structured summary of configuration keys and their values extracted by the mapper |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`PROJECT.yaml`** | A manifest file in a project directory that declares wiki pages, source files, and metadata for automated curation |
| **`SCAN_ROOTS`** | Directories the curation pipeline watches for new/changed projects (home dir + `~/projects`) |
| **FastAPI** | A modern Python web framework used to build the mapper's REST API |
| **`nologin`** | A shell assigned to service accounts that prevents interactive login, enhancing security |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:12 PM EST.*
