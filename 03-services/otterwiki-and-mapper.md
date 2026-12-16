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

- **Commit scanning:** Tracks `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` (home dir and `~/projects`) that contains a `PROJECT.yaml`. It records the HEAD SHA per repo and diffs against the last known SHA to find changed files.
- **State persistence:** All curation state (pending files, last curated timestamps, repo SHAs) is stored in `~/.cache/raphael_wiki_state.json`.
- **User-aware scheduling:** The daemon checks `is_user_busy()`—if Raphael has active tasks or the user was active within the last 20 seconds, curation pauses to avoid resource contention.
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) via their `/health` endpoints, picking whichever is reachable first.
- **RAG enrichment:** `query_rag()` sends queries to the RAG service (`raphael-rag` on port `8002`) to pull relevant context for page synthesis.
- **Publishing:** `wiki_write` accepts a page path and Markdown content, base64-encodes the body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.

### Raphael Mapper — Deployment Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `homelab-iac/deploy_mapper.yml` |

The mapper supports a **Python parser** (`parsers/py_parser.py`) built on the stdlib `ast` module, extracting imports, classes, functions, and call relationships. It also provides Web Contract Maps and Config Key Maps for broader project introspection.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |
| Raphael RAG | `8002` | HTTP |

OtterWiki is reachable at `http://wiki.home` (resolved via local DNS). The mapper is accessed internally by Raphael's tooling at `http://orin-nano:8003`.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app on port `8003`, running as the `raphael` system user.

Both are `enabled` at boot and confirmed `running`.

### Ansible Playbooks

Deployment is fully automated from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `venv`, sets up the `raphael` system user, installs the systemd unit, and starts the service.
- OtterWiki deployment follows the same Ansible-driven pattern from `homelab-iac`.

### Wiki Write Flow (SSH)

The `wiki_write` tool executes this remote command sequence over SSH:

1. `mkdir -p` for the target directory inside `WIKI_REPO`
2. Base64-decode and write the Markdown file
3. `git add` the file
4. `git commit` (only if there's a staged diff) with message `Raphael: update <page>`

This ensures every wiki edit is version-controlled and attributable.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to enrich LLM prompts |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **SHA** | Secure Hash Algorithm — a git commit identifier (hex string) |
| **HEAD** | The latest commit on the current branch in a Git repo |
| **SSH** | Secure Shell — encrypted remote command execution protocol |
| **systemd** | Linux init system that manages services (start, stop, enable at boot) |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **Scout & Surgeon** | Raphael's code-editing pipeline: Scout (mapper) gathers structure cheaply, Surgeon applies targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their signatures |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **`PROJECT.yaml`** | A manifest file in a repo that declares wiki page slugs, source files, and RAG queries for automated curation |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **FastAPI** | A modern Python web framework used to build the mapper's REST API |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:32 AM EST.*
