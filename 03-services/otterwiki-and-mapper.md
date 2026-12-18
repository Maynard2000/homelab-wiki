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

The `curate_wiki` tool orchestrates a multi-stage pipeline:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files.
2. **Subject Synthesis** — `_wiki_planner.py` reads changed files (up to 4,500 chars each, redacted), queries the RAG service for context, and picks an available LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL`) via a `/health` probe.
3. **Page Generation** — The LLM synthesizes Markdown content. The `wiki_write` tool then base64-encodes the page, SSHes to `orin-nano`, writes it into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, and a commit fingerprint. The pipeline caps at `MAX_CYCLES_PER_COMMIT = 2` and respects a user-busy lock (`is_user_busy`) to avoid competing with active Raphael sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless: each request supplies a repo path and the service returns structured AST summaries. It supports Python parsing through the standard library `ast` module, with additional parsers for web contracts and configuration key extraction.

## Deployment & Wiring

### Ansible Playbooks

| Service | Playbook | Target |
|---------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

The mapper playbook (`~/homelab-iac/deploy_mapper.yml`) provisions the `/opt/raphael-mapper` directory, creates the `raphael` system user, sets up the Python virtual environment, and installs the systemd unit.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — Runs the OtterWiki application on port `8080`. State: `enabled` and `running`.
- **`raphael-mapper.service`** — Runs the FastAPI app on port `8003` under the `raphael` user. State: `enabled` and `running`.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki UI & Git backend |
| Raphael Mapper | `8003` | AST / contract parsing |
| Raphael RAG | `8002` | Vector search for curation |
| Raphael Router | `8085` | Request routing |

### SSH & Wiki Publishing

The `wiki_write` tool connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from config. It creates directories as needed (`mkdir -p`), writes the Markdown file, stages it with `git add`, and commits only if there are staged changes (`git diff --cached --quiet`). The `curate_wiki` tool also uses SSH to list remote pages (`find . -name '*.md'`) for cross-linking and taxonomy management.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from code and context |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit (e.g., `a1b2c3d`) |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start/stop |
| **Ansible** | An automation tool that provisions and configures servers using YAML playbooks |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (read/analyze via mapper) then Surgeon (make targeted edits) |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages |
| **PROJECT.yaml** | A manifest file in a project directory that declares wiki pages, source files, and metadata for curation |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted by the mapper |
| **Config Key Map** | A structured summary of configuration keys and their values extracted by the mapper |

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:25 PM EST.*
