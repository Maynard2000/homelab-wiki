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

The `curate_wiki` tool is the brain behind wiki content. It operates as a background daemon with the following workflow:

1. **Commit Detection:** `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-seen SHA stored in `~/.cache/raphael_wiki_state.json`. New commits produce a list of changed files.
2. **Project Discovery:** `_discover_project_repos` walks `SCAN_ROOTS` (`~/` and `~/projects/`), finds `PROJECT.yaml` manifests, and extracts page slugs, titles, RAG queries, and source file lists. Archived projects are skipped.
3. **LLM Synthesis:** `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking each. It reads source files (up to 4,500 chars, redacted), queries the RAG service for context, and synthesizes a wiki page.
4. **Publishing:** `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Throttling:** A `threading.Lock` prevents concurrent runs. The daemon respects a `is_user_busy()` check—if the user has active tasks or was active within the last 20 seconds, curation pauses. Each commit cycle is capped at `MAX_CYCLES_PER_COMMIT = 2`.

State is persisted in `~/.cache/raphael_wiki_state.json` and tracks paused status, pending files, last-curated timestamps, and repo SHAs.

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It supports:

- **Python parser** (`parsers/py_parser.py` via stdlib `ast`): extracts imports, classes, functions, and call graphs from `.py` files.
- **Web Contract Map:** parses route definitions and API contracts.
- **Config Key Map:** extracts configuration keys and their usage.

The service is stateless—each request parses the target repo on-the-fly and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `~/homelab-iac/deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — port `8080`, state `enabled`
- **`raphael-mapper.service`** — port `8003`, state `enabled`

The mapper runs as the `raphael` user (unprivileged, `nologin`). OtterWiki's systemd unit manages the wiki process serving the Git-backed repository.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

OtterWiki is accessible at `http://wiki.home` (resolved via local DNS). The mapper is queried internally by Raphael's tool chain—no external DNS entry is needed.

### SSH Publishing Path

`wiki_write` connects to `orin-nano` via SSH using a dedicated key (`SSH_KEY_PATH`) and user (`SSH_USER`). The remote command creates directories, decodes base64 content, writes the Markdown file, and runs `git add` + `git commit`. The `run_wiki_ssh` helper enforces a 15-second timeout.

### Related Services on `orin-nano`

For context, `orin-nano` also hosts several other Raphael services:

| Service | Port | Unit |
|---------|------|------|
| Raphael STT | `8001` | `raphael-stt.service` |
| Raphael RAG | `8002` | `raphael-rag.service` |
| Raphael Router | `8085` | `raphael-router.service` |
| Raphael TTS | `8880` | `raphael-tts.service` |

The RAG service (`raphael-rag`, port `8002`) is directly consumed by the wiki curation pipeline via `query_rag()` in `_wiki_planner.py`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages, used to avoid dependency conflicts |
| **SHA** | Secure Hash Algorithm — here refers to a Git commit hash (e.g., `abc123f`) identifying a specific commit |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before LLM generation to improve accuracy |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source code and context |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start/stop |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks |
| **SSH** | Secure Shell — encrypted protocol for remote command execution, used

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:26 PM EST.*
