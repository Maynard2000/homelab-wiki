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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates as a background daemon with the following key behaviors:

- **Commit detection:** Tracks `HEAD` SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. A fingerprint of all HEADs resets the cycle counter on new commits.
- **Pending file queue:** Changed files are merged into a `pending_files` list (capped at 50). State persists in `~/.cache/raphael_wiki_state.json`.
- **LLM selection:** `_wiki_planner.py` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, picking the first responsive backend.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag`, port `8002`) for contextual retrieval before synthesis.
- **Publishing:** `wiki_write` base64-encodes Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **User-awareness:** `is_user_busy()` pauses curation when active web tasks are running or the user interacted within the last 20 seconds.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing and is designed to be stateless—each request parses the target repo on demand and returns structured JSON.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS. The mapper is consumed internally by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` and `running`. The mapper runs under the unprivileged `raphael` system account with an isolated Python virtual environment at `/opt/raphael-mapper`.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, sets up the `venv`, installs the systemd unit, and starts the service.
- OtterWiki is similarly managed through `homelab-iac` playbooks, with its Git-backed `WIKI_REPO` serving as the content store.

### Wiki Write Flow

The `wiki_write` tool follows this sequence:

1. Validate and lint the page path and Markdown content (minimum 10 chars).
2. Base64-encode the content.
3. SSH into `orin-nano` using `SSH_KEY_PATH` and `SSH_USER`.
4. `mkdir -p` the target directory, decode and write the file.
5. `git add` and `git commit` with message `Raphael: update <page>`.
6. Return the published URL: `http://wiki.home/<slug>`.

### Curation Cycle

The `curate_wiki` daemon runs periodic cycles (max 2 per commit fingerprint). Each cycle:

1. Refreshes pending commits across all tracked repos.
2. Lists remote wiki pages via SSH for deduplication.
3. Synthesizes or updates pages using LLM + RAG context.
4. Updates the wiki home page with a timestamp and subject links.
5. Saves state to `~/.cache/raphael_wiki_state.json`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote login protocol used for wiki publishing |
| **venv** | Python Virtual Environment — an isolated Python installation to avoid dependency conflicts |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable on boot) |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **Scout & Surgeon** | Raphael's code-editing pipeline: Scout (mapper) inspects code cheaply, Surgeon makes targeted edits |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages |
| **PROJECT.yaml** | A manifest file in a repo that declares wiki page slugs, source files, and RAG queries for automated curation |
| **Web Contract Map** | A structured summary of API endpoints and their signatures produced by the mapper |
| **Config Key Map** | A structured summary of configuration keys and their values extracted from source repos |
| **HEAD** | The latest commit in a Git branch, used to detect new changes |
| **FastAPI** | A modern Python web framework used to build the `raphael-mapper` REST API |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:18 AM EST.*
