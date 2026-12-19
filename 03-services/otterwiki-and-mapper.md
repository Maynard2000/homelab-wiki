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

The `curate_wiki` tool is the brain behind OtterWiki. It operates as a background daemon with the following key behaviors:

- **Commit detection:** Tracks `HEAD` SHAs for `homelab-iac`, `lab-runner`, and any project under `SCAN_ROOTS` (`~/` and `~/projects/`) that contains a `PROJECT.yaml`. When a new fingerprint is detected, changed files are queued (up to 50 pending).
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) via `/health` endpoints, choosing whichever is responsive.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) to pull relevant context for each page synthesis.
- **User-awareness:** `is_user_busy()` pauses curation when active tasks exist in the web UI or within a 20-second activity window.
- **State persistence:** All progress is stored in `~/.cache/raphael_wiki_state.json`, tracking paused state, pending files, last curated timestamps, and repo SHAs.

### wiki_write — Publishing Mechanism

The `wiki_write` tool publishes pages via SSH to `orin-nano`. It:

1. Validates the page path (no spaces, no extra keys).
2. Lints the Markdown content (minimum 10 characters).
3. Base64-encodes the content and writes it to `WIKI_REPO/<page>`.
4. Commits with author `Raphael <raphael@homelab.local>`.
5. Returns the public URL: `http://wiki.home/<page-slug>`.

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). Supported parsers include:

- **Python** (`parsers/py_parser.py` via stdlib `ast`): extracts classes, functions, imports, and call graphs.
- **Web Contract Maps** and **Config Key Maps** for infrastructure and configuration files.

## Deployment & Wiring

### Ansible & Systemd

| Component | Detail |
|-----------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper system user | `raphael` (nologin) |
| Wiki systemd unit | `otterwiki.service` |
| Mapper systemd unit | `raphael-mapper.service` |

Both services are `enabled` at boot. The Ansible playbooks in `homelab-iac` handle initial provisioning, venv creation, and systemd unit registration.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is accessed internally by Raphael's tooling—no public-facing route is needed.

### SSH Wiring for wiki_write

The `wiki_write` tool connects via SSH using `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` from `config.py`. The remote command creates directories, decodes base64 content, and commits atomically. The `curate_wiki` tool also uses SSH to list remote pages (`find . -name '*.md'`) for cross-linking and taxonomy management.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to enrich LLM prompts |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **SHA** | Secure Hash Algorithm — a git commit identifier (short hex string) |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable on boot) |
| **Ansible** | Infrastructure-as-code tool for automating server provisioning and configuration |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their handlers |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **SCAN_ROOTS** | Directories (`~/`, `~/projects/`) scanned for `PROJECT.yaml` manifests |
| **nologin** | A shell that denies interactive login, used for service accounts |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:59 PM EST.*
