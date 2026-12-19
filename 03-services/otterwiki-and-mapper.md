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
| System user | `raphael` (`nologin`) |
| Framework | FastAPI |
| Deploy playbook | `homelab-iac/deploy_mapper.yml` |

The mapper supports a **Python parser** (`parsers/py_parser.py` via stdlib `ast`) that extracts imports, classes, functions, and call relationships. It also produces Web Contract Maps and Config Key Maps for broader project intelligence.

### OtterWiki Curation Pipeline

The `curate_wiki` tool operates as a background daemon with these key behaviors:

- **Commit detection:** Tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any `PROJECT.yaml`-bearing repo under `SCAN_ROOTS` (`~/`, `~/projects`).
- **Pending file queue:** Up to 50 files, deduplicated and merged across cycles.
- **LLM selection:** Probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints; picks the first responsive backend.
- **RAG enrichment:** Queries `RAG_URL/search` for contextual hits before synthesis.
- **User-awareness:** Pauses curation when the user is actively chatting (`is_user_busy()` checks active web tasks and a 20-second idle window).
- **State persistence:** JSON state at `~/.cache/raphael_wiki_state.json`.

### Wiki Write Tool (`wiki_write`)

Publishes Markdown pages over SSH. The tool:

1. Validates the page path (no spaces, no extra keys).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the body, SSHes into `WIKI_HOST`, writes the file, stages it, and commits as `Raphael: update <page>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both bind on `orin-nano`'s LAN IP (`192.168.1.116`). No reverse-proxy configuration is documented in the canonical files for these two services specifically, though `wiki.home` resolves to the OtterWiki instance.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` and `running`. The mapper runs under the unprivileged `raphael` system account with `nologin` shell.

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` handles installation to `/opt/raphael-mapper`, venv creation, and systemd unit setup.
- **OtterWiki:** Deployed via the broader `homelab-iac` playbook infrastructure; the wiki repo (`WIKI_REPO`) is managed on the target host.

### Curation Flow (End-to-End)

1. A commit lands in a watched repo.
2. `curate_wiki` detects changed files via `git_changed_files()`.
3. For each file, it reads source (up to 4500 chars, redacted), queries RAG for context, and synthesizes a wiki page via LLM.
4. The page is published through `wiki_write` over SSH to `orin-nano`.
5. The home page is updated with links to new/changed pages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **FastAPI** | A modern Python web framework for building APIs with automatic docs and async support |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground answers |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **SHA** | Secure Hash Algorithm — here, a Git commit identifier (hex string) |
| **SSH** | Secure Shell — encrypted remote-login protocol used for file transfers and commands |
| **systemd** | Linux init system that manages services (start/stop/enable on boot) |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads in a project |
| **Config Key Map** | A structured extraction of configuration keys and their values across files |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`SCAN_ROOTS`** | Directories (`~/`, `~/projects`) that `curate_wiki` scans for `PROJECT.yaml` manifests |
| **`PROJECT.yaml`** | A manifest file declaring a project's wiki pages, source files, and metadata |
| **`nologin`** | A shell that denies interactive login, used for service accounts |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:07 PM EST.*
