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

The mapper supports a **Python parser** (`parsers/py_parser.py` via stdlib `ast`) that extracts classes, functions, imports, and call relationships. It also produces Web Contract Maps and Config Key Maps for broader project introspection.

### OtterWiki Curation Pipeline

The `curate_wiki` tool operates as a background daemon with these key components:

- **State file:** `~/.cache/raphael_wiki_state.json` — tracks pending files, last curated SHAs, and pause/resume state.
- **Scan roots:** `~/homelab-iac`, `~/lab-runner`, plus any directory under `~/` or `~/projects/` containing a `PROJECT.yaml`.
- **Commit detection:** `_refresh_pending_commits` compares `git_head` against stored SHAs; new diffs queue up to 50 files.
- **LLM selection:** `_pick_llm_url` probes `ORIN_LLM_URL` (agx-orin) then `Z170N_LLM_URL` (z170n) via `/health` endpoint, falling back to agx-orin.
- **RAG enrichment:** `query_rag` hits the RAG service (`raphael-rag` on port `8002`) for contextual retrieval before synthesis.
- **User-busy guard:** `is_user_busy()` pauses curation when active web tasks exist or the user was active within the last 20 seconds.
- **Cycle limit:** `MAX_CYCLES_PER_COMMIT = 2` prevents runaway regeneration.

### Wiki Write Tool

`wiki_write` publishes pages over SSH:

1. Validates page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 chars).
3. Base64-encodes content, SSHes to `WIKI_HOST`, writes file, stages, and commits as `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` for boot persistence. The mapper runs under the unprivileged `raphael` system account with `nologin` shell.

### Ansible Playbooks

- **Mapper deployment:** `~/homelab-iac/deploy_mapper.yml` — installs to `/opt/raphael-mapper`, creates venv, sets up systemd unit.
- **Profile tracking:** `profile_infra.yaml` declares expected services with port, unit name, and desired state (`enabled`/`running`), serving as infrastructure-as-code documentation.

### Curation Workflow (End-to-End)

1. Developer pushes to `homelab-iac` or `lab-runner`.
2. `curate_wiki` daemon detects new commits via SHA comparison.
3. Changed files are queued; `_wiki_planner` synthesizes page content using LLM + RAG context.
4. `wiki_write` publishes via SSH to `orin-nano`, committing to the Git-backed wiki repo.
5. Pages appear at `http://wiki.home/<slug>` immediately.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context from a vector store before LLM generation |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote command execution protocol |
| **venv** | Python virtual environment — isolated package directory preventing dependency conflicts |
| **systemd** | Linux init system that manages service lifecycle (start, stop, restart, enable) |
| **Ansible** | Declarative automation tool for server provisioning and configuration |
| **FastAPI** | Modern Python web framework for building APIs with automatic docs and type validation |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (mapper queries for structure) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads in a project |
| **Config Key Map** | Extracted inventory of configuration keys and their locations across a codebase |
| **slug** | URL-friendly page identifier (e.g., `services/voice-stt-tts` maps to a `.md` file) |
| **PROJECT.yaml** | Manifest file declaring a project's wiki pages, source files, and metadata for auto-curation |

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:01 AM EST.*
