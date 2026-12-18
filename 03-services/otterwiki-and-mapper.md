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
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Framework | FastAPI |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports a **Python parser** (`parsers/py_parser.py` via stdlib `ast`) that extracts imports, classes, functions, and call relationships. It also produces Web Contract Maps and Config Key Maps for broader project introspection.

### OtterWiki Curation Pipeline

The `curate_wiki` tool operates as a background daemon with these key behaviors:

- **Repo scanning:** Watches `homelab-iac`, `lab-runner`, and any directory under `~/` or `~/projects/` containing a `PROJECT.yaml`. Archived projects are skipped.
- **Change detection:** Compares `git HEAD` against stored SHAs in `~/.cache/raphael_wiki_state.json`. New commits reset a cycle counter (`MAX_CYCLES_PER_COMMIT = 2`).
- **LLM selection:** Probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints; picks the first responsive one.
- **RAG enrichment:** Queries the RAG service (`raphael-rag` on port `8002`) for contextual hits before synthesis.
- **Publishing:** Writes pages via `wiki_write`, which base64-encodes content, SSHes to `orin-nano`, decodes into `WIKI_REPO`, and commits as user `Raphael <raphael@homelab.local>`.
- **User-awareness:** Pauses curation when the user is actively interacting with Raphael (checks `web.TASKS` and a 20-second idle window).

### Wiki Write Tool

`wiki_write` accepts `page` (relative path) and `content` (Markdown body). It validates the path via `lint_wiki_path`, enforces a minimum 10-character body via `lint_markdown`, then executes a remote shell command over SSH. The final URL follows the pattern `http://wiki.home/<slug>` (`.md` suffix stripped).

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on the LAN at `192.168.1.116`. OtterWiki is also accessible via the `wiki.home` hostname.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` to start on boot. The mapper runs under the unprivileged `raphael` system account with `nologin` shell.

### Ansible Playbooks

- **Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`, which provisions `/opt/raphael-mapper`, sets up the isolated Python venv, and installs the systemd unit.
- **OtterWiki:** Managed through `homelab-iac` playbooks targeting `orin-nano`.

### SSH & Git Integration

The curation pipeline connects to `orin-nano` using a dedicated SSH key (`SSH_KEY_PATH`) and user (`SSH_USER`). All wiki writes are Git-committed, providing a full audit trail. The state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last curated timestamps, repo SHAs, and pause/resume status.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree—a structured tree representation of source code used for static analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment—an isolated directory for Python packages |
| **RAG** | Retrieval-Augmented Generation—fetching relevant documents to ground LLM responses |
| **LLM** | Large Language Model—the AI model used to synthesize wiki content |
| **SSH** | Secure Shell—encrypted remote login protocol used for wiki writes |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable) |
| **Ansible** | Automation tool for configuring and deploying services declaratively |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze) then Surgeon (targeted edit) |
| **Web Contract Map** | A structured summary of API endpoints, routes, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **slug** | URL-friendly identifier for a wiki page (e.g., `services/otterwiki`) |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores Markdown pages |
| **PROJECT.yaml** | A manifest file in a project directory declaring wiki pages, files, and metadata for curation |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:24 PM EST.*
