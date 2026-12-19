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
| Install directory | `/opt/raphael-mapper` |
| Python environment | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports a **Python parser** (`parsers/py_parser.py` via stdlib `ast`) that extracts imports, classes, functions, and call relationships from source files.

### OtterWiki Curation Pipeline

The `curate_wiki` tool operates as a background daemon with these key components:

- **State file:** `~/.cache/raphael_wiki_state.json` tracks pending files, last curated commits, and pause/resume status.
- **Repo scanning:** Watches `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. Uses `git_changed_files()` to diff against stored SHAs.
- **LLM selection:** `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), falling back to agx-orin.
- **RAG integration:** `query_rag()` hits the RAG service at `RAG_URL` for contextual retrieval before synthesis.
- **Publishing:** `wiki_write` base64-encodes Markdown, SSHes into `WIKI_HOST`, writes the file, and commits with author `Raphael <raphael@homelab.local>`.
- **User-awareness:** `is_user_busy()` pauses curation when active tasks exist or the user was active within the last 20 seconds.

### Wiki Write Tool

`wiki_write` accepts `{"page": "<path>.md", "content": "<markdown>"}`, validates the path via `lint_wiki_path`, lints the body via `lint_markdown` (minimum 10 chars), then executes a remote SSH command to create directories, decode content, and commit. Returns a confirmation URL like `http://wiki.home/<slug>`.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on `orin-nano`'s LAN IP `192.168.1.116`. OtterWiki is fronted at `wiki.home` (likely via reverse proxy or DNS).

### Systemd Units

- `otterwiki.service` — enabled, running
- `raphael-mapper.service` — enabled, running

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the venv, and installs the systemd unit.
- **OtterWiki:** Deployed via the broader `homelab-iac` playbook collection (profile infra confirms state).

### Curation Flow (End-to-End)

1. `curate_wiki` daemon starts, loads state from `~/.cache/raphael_wiki_state.json`.
2. Scans repos for new commits since last known SHA.
3. For each changed file, synthesizes a wiki page using LLM + RAG context.
4. Calls `wiki_write` which SSHes to `orin-nano`, writes Markdown to `WIKI_REPO`, and commits.
5. Updates home page with links to new/updated pages.
6. Respects `MAX_CYCLES_PER_COMMIT = 2` to avoid runaway loops.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **FastAPI** | A modern Python web framework for building APIs, used here for the mapper's HTTP interface |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before LLM generation to ground responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source material |
| **SSH** | Secure Shell — encrypted remote login protocol used to write files and run commands on `orin-nano` |
| **systemd** | Linux init system responsible for starting/stopping services and enabling them at boot |
| **Ansible** | Automation tool for provisioning and configuring servers via declarative YAML playbooks |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" inspects code via the mapper, "Surgeon" makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted by the mapper |
| **Config Key Map** | A structured summary of configuration keys and their values extracted from config files |
| **SHA** | Secure Hash Algorithm — a git commit identifier (short hash) used to track which commits have been processed |
| **slug** | A URL-friendly identifier for a wiki page (e.g., `services/voice-stt-tts.md`) |
| **daemon** | A background process that runs continuously without user interaction |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:53 PM EST.*
