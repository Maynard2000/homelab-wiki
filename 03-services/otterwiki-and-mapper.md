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
| System user | `raphael` (nologin) |
| Playbook | `deploy_mapper.yml` |

The mapper supports a **Python parser** (`parsers/py_parser.py` via stdlib `ast`) that extracts classes, functions, imports, and call relationships. It also produces **Web Contract Maps** and **Config Key Maps** for non-Python artifacts.

### OtterWiki Curation Pipeline

The `curate_wiki` tool operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across `homelab-iac`, `lab-runner`, and any discovered `PROJECT.yaml` repos. When a new fingerprint is detected, changed files are queued (up to 50 pending).
- **LLM selection:** `_wiki_planner.py` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, picking whichever is reachable.
- **RAG enrichment:** Queries the RAG service (`raphael-rag` on port `8002`) for contextual hits before synthesizing pages.
- **User-awareness:** The `is_user_busy()` check pauses curation when active tasks exist or the user was active within the last 20 seconds.
- **State persistence:** All progress is stored in `~/.cache/raphael_wiki_state.json`.

### Wiki Write Tool

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the body, SSHes into `WIKI_HOST`, writes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |
| Raphael RAG | `8002` | HTTP |

All services bind on `orin-nano` (`192.168.1.116`). The wiki is reachable at `http://wiki.home` via DNS/reverse-proxy routing.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user.

Both are `enabled` at boot and confirmed `running` in infrastructure profiles.

### Ansible Playbooks

Deployment is automated from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs the systemd unit, and starts the service.
- OtterWiki is similarly managed through Ansible roles in the same repository.

### Curation Flow (End-to-End)

1. `curate_wiki` detects new commits via `git_changed_files`.
2. `_wiki_planner.py` reads source files (up to 4500 chars), queries RAG for context, and synthesizes a wiki page via LLM.
3. `wiki_write` publishes the page over SSH to `WIKI_REPO` on `orin-nano`.
4. OtterWiki serves the updated content at `http://wiki.home`.

The cycle repeats on a periodic review schedule, with a maximum of 2 curation cycles per commit to avoid runaway loops.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write files to the wiki server |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **systemd** | Linux init system that manages services (start/stop/enable) |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **FastAPI** | A modern Python web framework for building APIs |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, routes, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **WIKI_REPO** | The Git repository path on the server where wiki Markdown files are stored |
| **PROJECT.yaml** | A manifest file in a project repo that declares wiki pages, source files, and metadata for curation |
| **fingerprint** | A hash of all tracked repo HEAD SHAs, used to detect when new commits warrant curation |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:31 AM EST.*
