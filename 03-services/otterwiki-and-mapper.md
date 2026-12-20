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

The `curate_wiki` tool is the brain behind wiki content. It operates as a background daemon with these key behaviors:

- **Repo scanning:** Watches `homelab-iac` (`IAC_DIR`), `lab-runner` (`RUNNER_DIR`), and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml` manifest. Archived projects are skipped.
- **Change detection:** Tracks `git_head` SHAs per repo. On each cycle, it diffs against the last known SHA to build a `pending_files` queue (capped at 50 entries).
- **LLM synthesis:** Picks a healthy LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL`) by health-checking `/health`, then generates page content.
- **RAG enrichment:** Queries the RAG service (`RAG_URL`) for contextual hits to ground generated pages.
- **Publishing:** Uses `wiki_write` which SSHes into `orin-nano`, writes the Markdown file into `WIKI_REPO`, and commits it as `Raphael: update <page>`.
- **State persistence:** All tracking state lives in `~/.cache/raphael_wiki_state.json`—pending files, last curated timestamps, repo SHAs, and pause/resume flags.
- **User-awareness:** The `is_user_busy()` check pauses curation when active tasks are running or the user has been active within the last 20 seconds.

### Raphael Mapper — Parsers & Deployment

The mapper runs under an isolated Python `venv` at `/opt/raphael-mapper`, owned by the unprivileged `raphael` system user (`nologin` shell). It supports:

1. **Python parser** (`parsers/py_parser.py` via stdlib `ast`): Extracts imports, classes, functions, and call graphs.
2. **Web Contract Map:** Parses route definitions and API contracts.
3. **Config Key Map:** Discovers configuration keys across project files.

The service is stateless—each request parses the target repo on-the-fly and returns structured JSON.

### `wiki_write` Tool Internals

The `wiki_write` tool accepts `page` (relative path) and `content` (Markdown body). It validates the path via `lint_wiki_path`, lints the Markdown for minimum length (10 chars), base64-encodes the content, then executes a remote command over SSH that creates directories, writes the file, and commits to Git with author `Raphael <raphael@homelab.local>`.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | (managed in `homelab-iac`) | `orin-nano` |

The mapper playbook provisions the `/opt/raphael-mapper` directory, sets up the Python venv, creates the `raphael` system user, and installs the systemd unit.

### Systemd Units

Both services use standard systemd units:

- **`otterwiki.service`** — Port `8080`, state `enabled` and `running`.
- **`raphael-mapper.service`** — Port `8003`, state `enabled` and `running`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| RAG (dependency) | `8002` | HTTP |
| Raphael Router | `8085` | HTTP |

The curation pipeline depends on the RAG service (`raphael-rag` on port `8002`) for contextual retrieval and on an LLM endpoint (either `agx-orin` or `z170n`) for content generation.

### SSH Wiring

`wiki_write` and `curate_wiki` connect to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from config. Remote commands use `BatchMode=yes` and `ConnectTimeout=5` for reliability. The `WIKI_REPO` path on the remote host is the Git working tree that OtterWiki serves.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground output |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **FastAPI** | A modern Python web framework for building APIs |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **systemd** | The init system and service manager on Linux; manages unit lifecycle |
| **Ansible** | An automation tool for provisioning and configuration management |
| **SSH** | Secure Shell — encrypted remote terminal protocol used for file publishing |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit |
| **Scout & Surgeon** | Raphael's code-editing pipeline: Scout (mapper) gathers structure, Surgeon applies edits |
| **Web Contract Map** | A structured summary of API routes and their signatures |
| **Config Key Map** | A structured inventory of configuration keys found across project files |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`PROJECT.yaml`** | A manifest file in a project directory that declares wiki pages, source files, and metadata for curation |
| **`curate_wiki`** | The tool that automates wiki page discovery, synthesis, and publishing |
| **`wiki_write`** | The tool

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:43 PM EST.*
