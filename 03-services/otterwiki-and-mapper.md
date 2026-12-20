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

1. **Commit detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **Project discovery** — `_discover_project_repos` reads each `PROJECT.yaml` for page slugs, source files, and RAG queries. Archived projects are skipped.
3. **LLM synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) and generates page content. It also queries the RAG service (`raphael-rag` on port `8002`) for contextual hits.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary` rebuilds glossary anchors and linkifies pages after each cycle.

State is persisted to `~/.cache/raphael_wiki_state.json`. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user tasks.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is fully stateless—it receives a repo path or URL, parses it, and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

- **OtterWiki:** Deployed via the standard `homelab-iac` playbook suite. The systemd unit `otterwiki.service` is enabled and starts on boot.
- **Raphael Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`. The playbook creates the `raphael` system user, sets up the `/opt/raphael-mapper` virtualenv, and installs `raphael-mapper.service`.

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (resolved via local DNS). The mapper is accessed internally by Raphael's tool chain—no external DNS entry is needed.

### SSH & Git Integration

`wiki_write` connects to `orin-nano` using the SSH key at `SSH_KEY_PATH` with user `SSH_USER`. Remote commands create directories, decode base64 content, and run `git add`/`git commit` inside `WIKI_REPO`. The `curate_wiki` tool also uses SSH to list remote pages (`_list_remote_pages`) for taxonomy optimization.

### Systemd Units

Both services use standard systemd units with `enabled` state:

```
otterwiki.service      → port 8080, starts on boot
raphael-mapper.service → port 8003, starts on boot
```

Confirmed running in `profile_infra.yaml` alongside other `orin-nano` services (`raphael-router` on `8085`, `raphael-tts` on `8880`, `raphael-stt` on `8001`, `raphael-rag` on `8002`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's HTTP endpoints. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt to ground responses. |
| **LLM** | Large Language Model — the AI model used to synthesize wiki page content from source code and RAG hits. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structured code summaries; "Surgeon" applies targeted edits based on those summaries. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks are YAML files describing desired system state. |
| **SSH** | Secure Shell — encrypted remote-login protocol used to execute commands on `orin-nano` for wiki publishing. |
| **base64** | A binary-to-text encoding scheme; used to safely transmit Markdown content over SSH without shell-escaping issues. |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults extracted from source code. |
| **PROJECT.yaml** | A manifest file in a project directory declaring its wiki pages, source files, and RAG queries for automated curation. |
| **WIKI_REPO** | The

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:57 PM EST.*
