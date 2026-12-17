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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates as a background daemon with these key behaviors:

- **Commit scanning:** Tracks `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` (home dir, `~/projects`) that contains a `PROJECT.yaml`. It records the HEAD SHA per repo and diffs against the last known SHA to find changed files.
- **Pending queue:** Up to 50 files are queued in `pending_files`. A fingerprint (SHA-1 of all repo HEADs) resets the cycle counter when new commits land, allowing up to `MAX_CYCLES_PER_COMMIT` (2) curation passes per commit batch.
- **User-awareness:** The daemon checks `is_user_busy()`—if Raphael is actively handling web tasks or was active within the last 20 seconds, curation yields.
- **State persistence:** All state lives in `~/.cache/raphael_wiki_state.json` (paused flag, pending files, last curated timestamps, repo SHAs, cursor position).
- **LLM selection:** `_wiki_planner.py` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints and picks whichever is reachable, falling back to `agx-orin`.
- **RAG enrichment:** Before synthesis, `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) for top-k context hits relevant to the changed files.

### OtterWiki — Write Tool (`wiki_write`)

The `wiki_write` tool publishes pages via SSH:

1. Validates the page path (`lint_wiki_path`, no spaces allowed) and lints the Markdown body (minimum 10 chars).
2. Base64-encodes the content, then SSHes into `WIKI_HOST` as `SSH_USER` using `SSH_KEY_PATH`.
3. Creates directories, writes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing (extracting classes, functions, imports, and call graphs) and is designed to be extended with additional parsers. It runs as a FastAPI app, accepting repository paths and returning structured JSON summaries.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is exposed at `http://wiki.home` (resolved via local DNS/reverse proxy on the homelab network). The mapper is internal-only, consumed by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper`, running as the `raphael` system user.

Both are `enabled` at boot and confirmed `running` in infrastructure profiling.

### Ansible Playbooks

Deployment is driven from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs dependencies, and configures the systemd unit.
- OtterWiki deployment follows the same Ansible pattern from `homelab-iac`, with the wiki Git repo initialized at `WIKI_REPO` on the target host.

### SSH Wiring for Wiki Writes

The `wiki_write` and `curate_wiki` tools connect to `orin-nano` via SSH using a dedicated key (`SSH_KEY_PATH`) and user (`SSH_USER`). The connection uses `BatchMode=yes` and a 5-second connect timeout to fail fast if the host is unreachable. All remote commands are shell-quoted for safety.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **FastAPI** | A modern Python web framework for building APIs, used here for the mapper's HTTP interface |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context from a vector store before LLM synthesis |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **systemd** | Linux init system and service manager; units define how daemons start, stop, and restart |
| **Ansible** | An automation tool for provisioning and configuration management using YAML playbooks |
| **SHA** | Secure Hash Algorithm — here used to fingerprint Git commit history for change detection |
| **HEAD** | A Git pointer to the latest commit on the current branch |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" maps code structure cheaply, "Surgeon" makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected request/response shapes |
| **Config Key Map** | A structured summary of configuration keys and their values across a project

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:29 AM EST.*
