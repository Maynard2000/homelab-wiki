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

The `curate_wiki` tool orchestrates an automated documentation loop:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml`. It records the HEAD SHA per repo and diffs against the last known SHA to find changed files.
2. **Project Discovery** — `_discover_project_repos` reads each `PROJECT.yaml` manifest, skipping archived projects, and extracts page slugs, titles, and associated source files.
3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health` on each. It queries the RAG service (`raphael-rag` on port `8002`) for context, reads source files (capped at 4,500 chars each), and synthesizes Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume flags. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user tasks.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing and is designed to be extended with additional parsers for other languages. It exposes its API on port `8003` and is entirely stateless—each request parses the requested repository or file on the fly.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (resolved via local DNS). The mapper is accessed internally by Raphael's tooling—no external DNS entry is needed.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user on port `8003`.

Both are `enabled` at boot and confirmed `running`.

### Ansible & Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python `venv`, and installs the systemd unit.
- OtterWiki is similarly provisioned via Ansible, with its Git-backed `WIKI_REPO` initialized on `orin-nano`.

### SSH Publishing Flow

`wiki_write` uses SSH key authentication (`SSH_KEY_PATH`) to connect as `SSH_USER@WIKI_HOST`. The remote command creates directories, decodes the base64 payload, writes the file, and runs `git add` + `git commit`—all within a 15-second timeout. This keeps the wiki repository versioned without requiring a push/pull workflow.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's endpoints. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are retrieved from a vector store and fed to an LLM to ground its responses. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management, using YAML playbooks. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `a1b2c3d`) used to detect new changes since the last scan. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" gathers structured context via the mapper, "Surgeon" applies targeted edits. |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages. |
| **PROJECT.yaml** | A manifest file in a project directory declaring its wiki pages, source files, and metadata for automated curation. |
| **base64** | A binary-to-text encoding scheme used to safely transmit Markdown content over SSH without shell-escaping issues. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:57 PM EST.*
