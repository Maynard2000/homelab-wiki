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

The `curate_wiki` tool is the brain behind OtterWiki. It operates as a background daemon with these key behaviors:

- **Commit scanning:** Tracks `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` (home directory and `~/projects`) that contains a `PROJECT.yaml`. It records the HEAD SHA per repo and diffs against the last known SHA to find changed files.
- **State persistence:** All curation state (pending files, last curated timestamps, repo SHAs, pause flag) is stored in `~/.cache/raphael_wiki_state.json`.
- **User-awareness:** The daemon checks `is_user_busy()`—if Raphael has active tasks or the user interacted within the last 20 seconds, curation yields.
- **Cycle limit:** A maximum of 2 curation cycles run per new commit fingerprint to prevent runaway loops.
- **LLM selection:** `_wiki_planner.py` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints and picks whichever is reachable.
- **RAG enrichment:** Before synthesis, `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) to pull relevant context chunks.

### wiki_write — Publishing Mechanism

The `wiki_write` tool publishes pages to OtterWiki via SSH:

1. Validates the page path (no spaces, must end in `.md`) and lints the Markdown content (minimum 10 characters).
2. Base64-encodes the content and sends it over SSH to `orin-nano`.
3. On the remote host: creates directories, writes the file, stages it, and commits with the message `Raphael: update <page>` under the identity `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### raphael-mapper — Deployment Details

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-mapper` |
| Python environment | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |
| Supported parsers | Python (`parsers/py_parser.py` via stdlib `ast`) |

The mapper is fully stateless—it parses whatever repository path is sent in the request and returns structured output. No database or persistent storage is required.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is exposed at `http://wiki.home` (resolved via local DNS). The mapper is internal-only, consumed by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — enabled, running. Serves the wiki on port `8080`.
- **`raphael-mapper.service`** — enabled, running. Serves the FastAPI app on port `8003` under the `raphael` system user.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — Provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs the FastAPI app, and enables the systemd unit.
- OtterWiki deployment is handled via its own playbook (referenced in `homelab-iac`).

### Curation Flow (End-to-End)

1. Developer pushes a commit to `homelab-iac` or `lab-runner`.
2. `curate_wiki` daemon detects the new SHA, extracts changed file paths.
3. For each changed file, the planner reads source (up to 4500 chars, redacted), queries RAG for context, and synthesizes a wiki page via LLM.
4. The generated Markdown is published via `wiki_write` over SSH to `orin-nano`.
5. OtterWiki serves the updated page at `http://wiki.home/<slug>`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper as a lightweight HTTP microservice. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate an answer, improving accuracy. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages startup, shutdown, and restart policies for daemons. |
| **SHA** | Secure Hash Algorithm — here refers to a Git commit hash (e.g., `a1b2c3d`) uniquely identifying a repository state. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" inspects code via the mapper, "Surgeon" makes targeted edits based on structured summaries. |
| **Web Contract Map** | A structured summary of API endpoints, request/response shapes, and routing extracted from source code. |
| **Config Key Map** | A structured inventory of configuration keys and their values extracted from config files. |
| **PROJECT.yaml** | A manifest file in a repository that declares its wiki pages, source files, and domain—used by `curate_wiki`

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:40 AM EST.*
