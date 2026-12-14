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

Both units are set to `enabled` (start on boot) and confirmed `running` in `profile_infra.yaml`.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, and any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, it resets the cycle counter.
- **Pending file queue:** Changed files are collected via `git_changed_files` (last 15 commits since last known SHA) and merged into a `pending_files` list capped at 50 entries.
- **LLM selection:** `_pick_llm_url` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) health endpoints, choosing whichever is reachable.
- **RAG enrichment:** `query_rag` hits the RAG service (`raphael-rag` on port `8002`) to pull relevant context for page synthesis.
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid competing with interactive sessions.
- **State persistence:** All state is stored in `~/.cache/raphael_wiki_state.json`, tracking paused status, pending files, last-curated timestamps, and repo SHAs.

### OtterWiki — Write Path (`wiki_write`)

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content, SSHes into `WIKI_HOST`, writes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It supports:

- **Python parser** (`parsers/py_parser.py`): Uses the stdlib `ast` module to extract classes, functions, imports, and call relationships.
- **Web Contract Map:** Parses route definitions and API contracts.
- **Config Key Map:** Extracts configuration keys and their usage.

The Ansible playbook `deploy_mapper.yml` in `homelab-iac` handles full deployment.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is exposed at `http://wiki.home`. The mapper is internal-only, consumed by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — enabled, running
- **`raphael-mapper.service`** — enabled, running

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the venv, and installs the systemd unit.
- **OtterWiki:** Deployed via the standard `homelab-iac` playbook structure; the wiki repo (`WIKI_REPO`) is managed on the remote host.

### SSH & Automation

The `curate_wiki` daemon connects to `orin-nano` using `SSH_KEY_PATH` and `SSH_USER` credentials. Remote page listing uses `find` over SSH with a 10-second timeout. All wiki writes go through `run_wiki_ssh` with a 15-second timeout.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's parsing endpoints. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a knowledge base to ground LLM responses. |
| **LLM** | Large Language Model — the AI model used to synthesize wiki page content from source files and RAG hits. |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit lifecycle (start, stop, enable on boot). |
| **Ansible** | An automation tool for provisioning and configuration management, used here via playbooks in `homelab-iac`. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structured code summaries; "Surgeon" applies targeted edits. |
| **Web Contract Map** | A structured summary of API routes, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured inventory of configuration keys and where they are referenced in code. |
| **HEAD SHA** | The Git commit hash of the latest commit on a branch, used to detect new changes. |
| **`PROJECT.yaml`** | A manifest file in a project directory that declares wiki page slugs, source files, and RAG queries for automated curation. |
| **`WIKI_REPO`** | The Git repository path on the server where OtterWiki stores all Markdown pages. |
| **`SCAN_ROOTS`** | Directories scanned for `PROJECT.yaml` files to discover projects needing wiki coverage. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:24 AM EST.*
