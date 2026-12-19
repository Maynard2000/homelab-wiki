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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with these key behaviors:

- **Commit detection:** Tracks `git_head` SHAs for `homelab-iac`, `lab-runner`, and any project discovered via `PROJECT.yaml` manifests under `SCAN_ROOTS` (`~/` and `~/projects`). When a new fingerprint is detected, changed files are queued (up to 50 pending).
- **LLM selection:** `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), picking the first responsive endpoint.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) for contextual retrieval before synthesis.
- **Publishing:** `wiki_write` base64-encodes Markdown content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **State persistence:** All progress is saved to `~/.cache/raphael_wiki_state.json`, including pending files, last-curated timestamps, and a cursor for incremental processing.
- **User-awareness:** `is_user_busy()` pauses curation when active web tasks are running or the user has been active within the last 20 seconds.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install path | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing (extracting classes, functions, imports, and call graphs) and is designed to be stateless—each request parses the target repository fresh, returning structured JSON summaries.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is exposed at `http://wiki.home` (resolved via local DNS). The mapper is internal-only, consumed by Raphael's tool-calling layer.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user on port `8003`.

Both are `enabled` for boot persistence.

### Ansible & Playbooks

Deployment is fully codified in `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.
- **OtterWiki** is similarly managed through Ansible roles in the same repository.

### Wiki Write Flow (SSH)

The `wiki_write` tool executes a remote command chain over SSH:

1. `mkdir -p` ensures the target directory exists in `WIKI_REPO`.
2. Base64-decoded content is written to the `.md` file.
3. `git add` + `git commit` records the change with a descriptive message (`Raphael: update <page>`).
4. The tool returns a confirmation with the public URL path.

### Curation Cycle

The `curate_wiki` daemon runs periodic cycles (max 2 per commit fingerprint). Each cycle:

1. Refreshes pending commits from tracked repos.
2. Lists remote wiki pages via SSH for deduplication.
3. Synthesizes or updates pages using LLM + RAG context.
4. Updates the wiki home page with timestamps and links.
5. Saves state and sleeps until the next trigger.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground responses |
| **LLM** | Large Language Model — the AI model used for text synthesis and code analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable on boot) |
| **Ansible** | Infrastructure-as-code tool for automating server provisioning and configuration |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout (mapper queries for context) then Surgeon (targeted edits) |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages |
| **PROJECT.yaml** | A manifest file in project roots declaring wiki pages, source files, and metadata for curation |
| **SCAN_ROOTS** | Directories (`~/`, `~/projects`) scanned for `PROJECT.yaml` manifests to discover repos |
| **commit fingerprint** | A SHA1 hash of all tracked repo HEADs, used to detect when new commits warrant curation |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:06 AM EST.*
