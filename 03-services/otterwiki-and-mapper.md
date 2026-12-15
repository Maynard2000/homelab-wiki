# OtterWiki & AST Repo Mapper

## Purpose & Architecture

OtterWiki and `raphael-mapper` are two complementary services on `orin-nano` that power the homelab's documentation pipeline and code-intelligence layer.

**OtterWiki** is a self-hosted, Git-backed Markdown wiki accessible at `http://wiki.home` on port `8080`. It serves as the single source of truth for homelab documentation. Pages live in a Git repository (`WIKI_REPO`) on the server, giving every edit a full version history. Raphael curates content automatically: the `curate_wiki` tool watches `homelab-iac` and `lab-runner` (plus any project with a `PROJECT.yaml`) for new commits, discovers changed files, synthesizes wiki pages via an LLM, and publishes them through `wiki_write` over SSH.

**`raphael-mapper`** is a stateless FastAPI microservice on port `8003` that parses source repositories on-the-fly into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps. It exists to support Raphael's **Scout & Surgeon** code-editing pipeline—instead of reading entire files into context, Raphael queries the mapper and receives structured summaries of imports, classes, functions, and call graphs in roughly 1.5k–3k tokens. This dramatically reduces context-window consumption during multi-file code analysis.

Both services run on `orin-nano` (`192.168.1.116`), are managed by systemd, and are deployed via Ansible playbooks from `homelab-iac`.

## Configuration & Components

### Service Inventory

| Service | Host (`IP`) | Port | Unit |
|---------|-------------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

Both units are set to `enabled` (start on boot) and confirmed `running` in the `profile_infra.yaml` detected-services list.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates automated wiki maintenance:

- **Repo scanning:** Watches `homelab-iac` (`IAC_DIR`) and `lab-runner` (`RUNNER_DIR`), plus any directory under `SCAN_ROOTS` (`~/` and `~/projects`) containing a `PROJECT.yaml` manifest.
- **Change detection:** `_refresh_pending_commits` compares `git_head` against stored SHAs, collecting changed files into a `pending_files` queue (capped at 50).
- **LLM synthesis:** `_wiki_planner` picks an available LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL`) by health-checking `/health`, then generates page content.
- **RAG enrichment:** `query_rag` hits the RAG service (`raphael-rag` on port `8002`) for contextual retrieval before synthesis.
- **Publishing:** `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits as user `Raphael <raphael@homelab.local>`.
- **State:** Persisted at `~/.cache/raphael_wiki_state.json`—tracks pending files, last-curated timestamps, repo SHAs, and pause/resume status.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless—it parses repositories on demand and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, installs the Python venv, and enables `raphael-mapper.service`.
- **OtterWiki:** Deployed via its own Ansible role in `homelab-iac`; the `otterwiki.service` unit manages the process on port `8080`.

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is exposed at `http://wiki.home` (resolved via local DNS). The mapper is internal-only, consumed by Raphael's tool layer.

### Systemd Units

Both services use `enabled` state, ensuring they start on boot. The `profile_infra.yaml` confirms both are detected as `running` alongside other `orin-nano` services (`raphael-router` on `8085`, `raphael-tts` on `8880`, `raphael-stt` on `8001`, `raphael-rag` on `8002`, `qdrant` on `6333`, `nfs-server` on `2049`).

### Wiki Write Flow

1. `wiki_write` receives `page` (relative path) and `content` (Markdown body).
2. Content is linted (`lint_markdown`, min 10 chars) and path-validated (`lint_wiki_path`).
3. Body is base64-encoded, sent via `run_wiki_ssh` with a 15-second timeout.
4. Remote command: `mkdir -p` → decode → `git add` → `git commit` (skips if no diff).
5. Returns published URL: `http://wiki.home/<page-slug>`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **FastAPI** | A modern Python web framework for building APIs, used here for the mapper's HTTP interface |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to enrich LLM prompts |
| **LLM** | Large Language Model — the AI model used to synthesize wiki page content |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write files to `orin-nano` |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable on boot) |
| **Ansible** | Declarative IT automation tool used to deploy and configure services |
| **Scout & Surgeon** | Raphael's code-editing pattern: "scout" with the mapper for structure, then "surgery" with targeted edits |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads in a codebase |
| **Config Key Map** | A structured summary of configuration keys and their locations across a project |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`PROJECT.yaml`** | A manifest file in a project directory that declares wiki page slugs, source files, and metadata for automated curation |
| **`curate_wiki`** | The Raphael tool that watches repos for changes and auto-generates/updates wiki pages |
| **`wiki_write`** | The Raphael tool that publishes a single Markdown page to OtterWiki via SSH + Git commit |

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:58 AM EST.*
