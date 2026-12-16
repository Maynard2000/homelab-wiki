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

The `curate_wiki` tool is the brain behind OtterWiki's content lifecycle. It operates as a background daemon with the following key behaviors:

- **Commit detection:** Tracks `HEAD` SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. A fingerprint of all repo heads is computed; when it changes, changed files are queued (up to 50 pending).
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) via `/health` endpoints, falling back to agx-orin.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag`, port `8002`) for contextual retrieval before synthesis.
- **State persistence:** All curation state (pending files, last curated timestamps, cursor position, pause flag) is stored in `~/.cache/raphael_wiki_state.json`.
- **User-awareness:** `is_user_busy()` checks active web tasks and recent activity (20-second window) to avoid competing with interactive sessions.
- **Cycle limit:** `MAX_CYCLES_PER_COMMIT = 2` prevents runaway regeneration.

### `wiki_write` — Publishing Mechanism

The `wiki_write` tool handles page creation and updates:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content and SSHes into `orin-nano` to write the file into `WIKI_REPO`.
4. Commits with author `Raphael <raphael@homelab.local>` and message `Raphael: update <page>`.
5. Returns the public URL: `http://wiki.home/<page-slug>`.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing and is designed to be extended with additional parsers for other languages and contract types (Web Contract Maps, Config Key Maps).

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |
| Raphael RAG | `8002` | HTTP |

All services bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS/reverse-proxy. The mapper is consumed internally by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — state: `enabled`, confirmed `running`.
- **`raphael-mapper.service`** — state: `enabled`, confirmed `running`. Runs as the unprivileged `raphael` system user from `/opt/raphael-mapper`.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, sets up the Python venv, creates the `raphael` system user, and installs the systemd unit.
- OtterWiki deployment follows the same Ansible-driven pattern from `homelab-iac`.

### Curation Wiring

The `curate_wiki` daemon connects to:

- **Git repos** via `subprocess` (`git log`, `git rev-parse HEAD`).
- **RAG service** at `RAG_URL` (port `8002`) for semantic search.
- **LLM endpoints** on `orin-nano` or `z170n` for page synthesis.
- **OtterWiki** via SSH (`SSH_USER@WIKI_HOST`) using `wiki_write` for publishing.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate a response, improving accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on agx-orin or z170n) used to synthesize wiki content from source files and RAG hits. |
| **FastAPI** | A modern Python web framework used to build `raphael-mapper`'s HTTP API. |
| **venv** | Python virtual environment — an isolated directory for Python packages, keeping `raphael-mapper`'s dependencies separate from the system. |
| **systemd** | The init system and service manager on Linux; units like `otterwiki.service` define how a program starts, stops, and restarts. |
| **Ansible** | An automation tool for provisioning and configuring servers; playbooks like `deploy_mapper.yml` codify infrastructure setup. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" uses the mapper to understand code structure cheaply, "Surgeon" makes targeted edits. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and schemas extracted by the mapper. |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults extracted by the mapper. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:54 PM EST.*
