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

### Raphael Mapper Details

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-mapper` |
| Python environment | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Framework | FastAPI |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports a **Python parser** (`parsers/py_parser.py` via stdlib `ast`) that extracts imports, classes, functions, and call graphs from source files. It also produces Web Contract Maps and Config Key Maps for broader project introspection.

### OtterWiki Curation Pipeline

The `curate_wiki` tool operates as a background daemon with these key behaviors:

- **Commit detection:** Tracks `HEAD` SHAs for `homelab-iac`, `lab-runner`, and any project with a `PROJECT.yaml` under `SCAN_ROOTS` (`~/` and `~/projects/`). Changed files are queued in a pending list (max 50).
- **LLM selection:** Probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints; picks the first responsive backend for page synthesis.
- **RAG enrichment:** Queries the RAG service (`raphael-rag`, port `8002`) for contextual hits before generating content.
- **Publishing:** Writes pages via `wiki_write`, which base64-encodes Markdown, SSHes into `orin-nano`, decodes into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **User-awareness:** Pauses curation when the user has active tasks (`is_user_busy()` checks `web.TASKS` and a 20-second idle window).
- **State persistence:** Maintains `~/.cache/raphael_wiki_state.json` with pending files, last-curated map, repo SHAs, and cycle counters (max 2 cycles per commit).

### Wiki Write Tool

`wiki_write` accepts `page` (relative path, no spaces) and `content` (Markdown, min 10 chars). It validates paths via `lint_wiki_path`, lints Markdown via `lint_markdown`, then executes a remote shell command over SSH with a 15-second timeout. The tool returns a confirmation with the published URL.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on `orin-nano`'s LAN IP (`192.168.1.116`). OtterWiki is fronted at `http://wiki.home` via DNS/reverse-proxy configuration elsewhere in the homelab.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` to start on boot. The mapper runs under the unprivileged `raphael` system account with `nologin` shell, installed in an isolated Python virtualenv at `/opt/raphael-mapper`.

### Ansible Playbooks

- **Mapper deployment:** `~/homelab-iac/deploy_mapper.yml` provisions the install directory, venv, systemd unit, and service start.
- **Profile tracking:** `profile_infra.yaml` records expected service state (port, unit, `enabled`/`running`) for drift detection and periodic review.

### Curation Wiring

The `curate_wiki` daemon pulls from `lab-runner/tools/_wiki_planner.py`, which discovers project repos via `PROJECT.yaml` manifests, reads source files (redacted, max 4500 chars), queries RAG for context, and synthesizes wiki pages. The planner also maintains a glossary (`_wiki_glossary`) and taxonomy optimizer (`_wiki_architect`) to keep the wiki organized.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to improve accuracy |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote-access protocol used to write wiki pages |
| **systemd** | Linux init system that manages services (start, stop, enable on boot) |
| **Ansible** | Automation tool for configuring and deploying services declaratively |
| **Scout & Surgeon** | Raphael's code-editing pipeline: Scout (mapper) inspects code cheaply, Surgeon makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their signatures |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **`PROJECT.yaml`** | A manifest file in a repo declaring its wiki pages, source files, and metadata for curation |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`curate_wiki`** | Raphael's background tool that watches repos for changes and auto-generates wiki pages |
| **`wiki_write`** | Raphael's tool that publishes a Markdown page to OtterWiki via SSH + Git commit |
| **`nologin`** | A shell that prevents interactive login, used for service accounts |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:24 AM EST.*
