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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates as a background daemon with the following mechanics:

- **Commit detection:** `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/` and `~/projects`) containing a `PROJECT.yaml`. It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files. A fingerprint hash of all HEADs resets the cycle counter when new commits land.
- **Pending queue:** Up to 50 files are queued in `pending_files`. State persists to `~/.cache/raphael_wiki_state.json`.
- **LLM selection:** `_pick_llm_url` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) via their `/health` endpoints, picking whichever responds first.
- **RAG enrichment:** `query_rag` sends queries to the RAG service (`raphael-rag`, port `8002`) to pull relevant context before synthesis.
- **Publishing:** `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid clobbering resources during interactive sessions.
- **Cycle cap:** `MAX_CYCLES_PER_COMMIT = 2` prevents runaway regeneration.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST extraction (imports, classes, functions, call graphs) and is designed to be stateless—each request parses the target repo on demand and returns structured JSON.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is accessed internally by Raphael's tool layer.

### Systemd Units

Both services run as systemd units on `orin-nano`:

- **`otterwiki.service`** — serves the wiki on port `8080`, state `enabled`.
- **`raphael-mapper.service`** — serves the FastAPI app on port `8003`, state `enabled`, running as the `raphael` system user.

### Ansible & Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.
- **`profile_infra.yaml`** — declares expected service state (port, unit name, `enabled`/`running`) for drift detection and periodic review.

### Wiki Write Flow (SSH)

`wiki_write` executes a remote command over SSH using `SSH_KEY_PATH` and `SSH_USER` credentials:

1. `mkdir -p` ensures the target directory exists in `WIKI_REPO`.
2. Base64-decoded content is written to the `.md` file.
3. `git add` + `git commit` records the change with a descriptive message (`Raphael: update <page>`).
4. The tool returns the public URL: `http://wiki.home/<page-slug>`.

### Curation Flow (End-to-End)

1. `curate_wiki` detects new commits across watched repos.
2. Changed files are read (up to 4,500 chars, redacted via `_exec.redact_text`).
3. RAG queries enrich context; LLM synthesizes a wiki page.
4. `_wiki_glossary.linkify_markdown` adds cross-links and glossary anchors.
5. `wiki_write` publishes the page; `_update_home` refreshes the wiki homepage with a timestamp.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM output |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from code and context |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages, keeping dependencies separate |
| **systemd** | The init system and service manager on Linux; manages unit lifecycle (start, stop, enable) |
| **SSH** | Secure Shell — encrypted protocol for remote command execution, used by `wiki_write` |
| **Scout & Surgeon** | Raphael's code-editing pipeline: Scout (mapper) inspects code cheaply, Surgeon makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted by the mapper |
| **Config Key Map** | A structured summary of configuration keys and their values extracted by the mapper |
| **`PROJECT.yaml`** | A manifest file in

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:44 AM EST.*
