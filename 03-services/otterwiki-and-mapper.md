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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates as a background daemon with the following key behaviors:

- **Commit scanning:** Tracks `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. It records each repo's HEAD SHA and diffs against the last known SHA to find changed files.
- **Pending queue:** Up to 50 files are queued in `pending_files`. A fingerprint (SHA-1 of all HEADs) resets the cycle counter on each new commit batch, allowing up to `MAX_CYCLES_PER_COMMIT` (2) curation passes per commit.
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, falling back to `agx-orin` if neither responds.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) to pull relevant context for each page synthesis.
- **State persistence:** All state lives in `~/.cache/raphael_wiki_state.json`—tracks pending files, last-curated timestamps, cursor position, and error history.
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid competing with interactive sessions.

### `wiki_write` — Publishing Mechanism

The `wiki_write` tool handles all page creation and updates:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content and SSHes into `orin-nano`.
4. Creates the directory, writes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
5. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### `raphael-mapper` — Deployment Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports a Python parser (`parsers/py_parser.py` via stdlib `ast`) that extracts imports, classes, functions, and call relationships. It also provides Web Contract Maps and Config Key Maps for infrastructure repositories.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on `orin-nano`'s LAN address `192.168.1.116`. OtterWiki is fronted by `wiki.home` DNS.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` to start on boot. The mapper runs under the unprivileged `raphael` system account.

### Ansible Playbooks

- **Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`, which provisions the `/opt/raphael-mapper` directory, sets up the Python venv, and installs the systemd unit.
- **OtterWiki:** Managed through `homelab-iac` playbooks; the wiki repo is cloned to `WIKI_REPO` on the target host.

### Curation Flow (End-to-End)

1. A commit lands in `homelab-iac` or `lab-runner`.
2. `curate_wiki` detects the new HEAD, diffs changed files, and queues them.
3. For each queued file, the planner reads source (up to 4500 chars, redacted), queries RAG for context, and synthesizes a wiki page via LLM.
4. The page is published via `wiki_write` over SSH to `orin-nano`.
5. The home page is updated with links to newly curated content.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to enrich LLM prompts |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source code |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **systemd** | Linux init system responsible for starting/managing services |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **HEAD** | Git pointer to the latest commit on a branch |
| **SHA** | Secure Hash Algorithm — used here as a Git commit identifier |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout (analyze via mapper) then Surgeon (apply targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and schemas extracted by the mapper |
| **Config Key Map** | A structured summary of configuration keys and values extracted from infrastructure files |
| **`PROJECT.yaml`** | A manifest file in a repo declaring its wiki pages, source files, and metadata for curation |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown pages |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:56 AM EST.*
