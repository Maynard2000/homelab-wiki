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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Stores SHA fingerprints per repo in `~/.cache/raphael_wiki_state.json`. On each cycle it calls `git_changed_files` to diff `HEAD` against the last-seen SHA, queuing changed files into a `pending_files` list (capped at 50).
- **Repo discovery:** Scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects/`) containing a `PROJECT.yaml` with `status: active`. Archived projects are skipped.
- **LLM selection:** `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) then `Z170N_LLM_URL` (z170n), picking the first responsive endpoint.
- **RAG enrichment:** `query_rag()` hits the RAG service at `RAG_URL/search` for contextual hits before synthesis.
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid competing with interactive sessions.
- **Cycle limit:** `MAX_CYCLES_PER_COMMIT = 2` prevents runaway regeneration on a single commit batch.

### OtterWiki — Write Path (`wiki_write`)

The `wiki_write` tool publishes pages via SSH:

1. Validates the page path (`lint_wiki_path`, no spaces allowed) and lints Markdown content (minimum 10 characters).
2. Base64-encodes the content, then runs a remote command over SSH (`run_wiki_ssh`) that: creates the directory, decodes the file into `WIKI_REPO`, stages it with `git add`, and commits as `Raphael <raphael@homelab.local>`.
3. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). Supported parsers include:

- **Python** (`parsers/py_parser.py` via stdlib `ast`): extracts imports, classes, functions, and call relationships.
- **Web Contract Maps** and **Config Key Maps** for non-Python project analysis.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

The mapper playbook provisions the `/opt/raphael-mapper` directory, sets up the Python venv, creates the `raphael` system user, and installs the systemd unit.

### Systemd Units

Both services use standard systemd units configured as `enabled` (boot-start) and verified `running`:

- **`otterwiki.service`** — binds port `8080`, serves the Git-backed wiki.
- **`raphael-mapper.service`** — binds port `8003`, runs the FastAPI application.

### Port Map (orin-nano)

| Service | Port | State |
|---------|------|-------|
| OtterWiki | `8080` | running |
| Raphael Mapper | `8003` | running |
| Raphael RAG | `8002` | running |
| Raphael Router | `8085` | enabled |

### SSH Wiring

The `curate_wiki` daemon connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from config. Remote commands use `BatchMode=yes` and `ConnectTimeout=5` for non-interactive, fail-fast execution. The `wiki_write` tool uses the same SSH path with a 15-second timeout.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's parsing endpoints. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate an answer, improving accuracy. |
| **SHA** | Secure Hash Algorithm — here refers to a Git commit hash (e.g., `a1b2c3d`) used to track which commits have already been processed. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; units define how daemons start, stop, and restart. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: "Scout" gathers structured context (via the mapper), "Surgeon" applies targeted edits. |
| **PROJECT.yaml** | A manifest file in a repo that declares its wiki pages, domain, and associated source files for automated curation. |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **BatchMode** | An SSH option that disables interactive prompts, ensuring automated scripts fail immediately rather than hanging on password prompts. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:46 PM EST.*
