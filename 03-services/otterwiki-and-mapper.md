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
| System user | `raphael` (unprivileged, `nologin`) |
| Framework | FastAPI |
| Deploy playbook | `homelab-iac/deploy_mapper.yml` |

The mapper supports a **Python parser** (`parsers/py_parser.py` via stdlib `ast`) that extracts classes, functions, imports, and call graphs. It also produces **Web Contract Maps** and **Config Key Maps** for broader project introspection.

### OtterWiki Curation Pipeline

The `curate_wiki` tool operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains per-repo SHA fingerprints in `~/.cache/raphael_wiki_state.json`. When `git_head` changes, it resets the cycle counter and queues changed files.
- **Repo discovery:** Scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml` with `status: active`.
- **LLM selection:** `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) then `Z170N_LLM_URL` (z170n), picking the first responsive endpoint.
- **RAG enrichment:** `query_rag()` hits the RAG service at `RAG_URL/search` for contextual hits before synthesis.
- **User-busy guard:** `is_user_busy()` pauses curation if active web tasks exist or the user was active within the last 20 seconds.
- **Cycle cap:** `MAX_CYCLES_PER_COMMIT = 2` prevents runaway regeneration.

### Wiki Write Tool (`wiki_write`)

Publishes a single Markdown page over SSH. The workflow:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints content via `lint_markdown` (minimum 10 characters).
3. Base64-encodes the body, SSHes to `WIKI_HOST`, writes the file, stages it, and commits as `Raphael: update <page>`.
4. Returns the published URL: `http://wiki.home/<slug>`.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS/reverse-proxy routing.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start automatically on boot. The mapper runs under the unprivileged `raphael` system account with `nologin` shell—no interactive access.

### Ansible Playbooks

- **Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`, which provisions `/opt/raphael-mapper`, sets up the isolated Python venv, and installs the systemd unit.
- **OtterWiki:** Managed through standard `homelab-iac` playbooks targeting `orin-nano`.

### Curation Wiring

The `curate_wiki` tool is invoked from `lab-runner` and orchestrates the full pipeline:

1. `_refresh_pending_commits()` diffs HEAD against stored SHAs across all tracked repos.
2. `_wiki_planner.py` discovers project pages from `PROJECT.yaml` manifests, reads source files (up to 4500 chars, redacted), and queries RAG for context.
3. An LLM synthesizes the wiki page content.
4. `wiki_write` publishes via SSH to `orin-nano`.
5. `_update_home()` regenerates the wiki homepage with timestamps and slug links.

State persists in `~/.cache/raphael_wiki_state.json` including `paused`, `pending_files`, `last_curated`, `cursor`, `tracks`, and `repo_shas`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source material |
| **SSH** | Secure Shell — encrypted remote login protocol used to write files to `orin-nano` |
| **systemd** | Linux init system and service manager responsible for starting/stopping daemons |
| **Ansible** | IT automation tool used to deploy and configure services declaratively |
| **Scout & Surgeon** | Raphael's code-editing pattern: "Scout" (mapper) gathers structure cheaply, "Surgeon" (LLM) makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their signatures in a project |
| **Config Key Map** | A structured summary of configuration keys and their values across a project |
| **SHA** | Secure Hash Algorithm — Git commit identifier (hex string) used to track repository state |
| **slug** | URL-friendly page identifier, e.g., `services/voice-stt-tts.md` |
| **PROJECT.yaml** | A manifest file declaring a project's wiki pages, source files, and metadata for curation |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:16 PM EST.*
