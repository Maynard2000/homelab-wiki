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

The `curate_wiki` tool orchestrates a multi-step loop:

1. **Commit detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **Project discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest can declare `pages` with slugs, titles, RAG queries, and source files.
3. **LLM synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) and generates page content from source files and RAG hits.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary and linkifies terms across pages.

State is persisted to `~/.cache/raphael_wiki_state.json` (pending files, repo SHAs, cursor position, pause flag). A work lock and user-busy check prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper exposes a FastAPI endpoint. Raphael sends a file path or repo reference; the mapper returns a compact structural summary—imports, class/function signatures, call relationships—without transmitting full source.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs venv, copies source, enables `raphael-mapper.service` |
| (OtterWiki playbook) | `orin-nano` | Provisions OtterWiki, enables `otterwiki.service` |

Both playbooks live in `~/homelab-iac/`.

### Systemd Units

- **`otterwiki.service`** — runs the OtterWiki process on port `8080`. State: `enabled` and `running`.
- **`raphael-mapper.service`** — runs the FastAPI app (via uvicorn) on port `8003` under the `raphael` system user. State: `enabled` and `running`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

OtterWiki is reachable at `http://wiki.home` (DNS/routing handled elsewhere in the homelab). The mapper is accessed internally by Raphael's tool layer on `localhost:8003` or via `orin-nano`'s LAN IP.

### SSH Publishing Path

`wiki_write` connects to `orin-nano` using `SSH_KEY_PATH` and `SSH_USER` (configured in `config.py`). The remote command creates directories, decodes base64 content, stages the file, and commits—only if the diff is non-empty. This ensures idempotent, atomic page updates.

### Curation Triggers

The `curate_wiki` tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. It runs as a daemon (`_DAEMON_STARTED` flag) with a threading lock to serialize work. Each commit cycle is capped at `MAX_CYCLES_PER_COMMIT = 2` to avoid runaway generation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory with its own packages, keeping dependencies separate |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start/stop |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks are YAML scripts |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM output |
| **LLM** | Large Language Model — the AI model used to synthesize wiki page content |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write files to `orin-nano` |
| **base64** | A binary-to-text encoding scheme; used to safely transmit Markdown over SSH commands |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structure, "Surgeon" applies targeted edits |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads in a codebase |
| **Config Key Map** | A structured summary of configuration keys and their locations across a project |
| **slug** | A URL-friendly identifier for a wiki page (e.g., `services/voice-stt-tts.md`) |
| **PROJECT.yaml** | A manifest file declaring a project's wiki pages, source files, and metadata for curation

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:55 AM EST.*
