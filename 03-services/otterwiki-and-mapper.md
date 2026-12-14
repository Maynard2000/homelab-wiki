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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any project discovered via `PROJECT.yaml` manifests under `SCAN_ROOTS` (`~/` and `~/projects/`). Changed files are collected from the last 15 commits since the last known SHA.
2. **Page Planning** — `_wiki_planner.py` discovers project repos by scanning for `PROJECT.yaml` files, skipping archived projects. Each manifest can define page slugs, titles, RAG queries, and source files.
3. **LLM Synthesis** — The planner picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) via health checks, then synthesizes page content grounded in RAG hits and source files.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, curated history, and pause/resume status. A lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install path | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing and is designed to extend to additional languages. It exposes its API on port `8003` and is entirely stateless—no database, no persistent storage.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on the LAN at `192.168.1.116`. OtterWiki is fronted at `http://wiki.home` via DNS.

### Systemd Units

Both services use dedicated [systemd](/glossary#systemd) units:

- **`otterwiki.service`** — `enabled`, `running`
- **`raphael-mapper.service`** — `enabled`, `running`

The mapper runs under the unprivileged `raphael` system account with a `nologin` shell, installed in an isolated Python virtual environment at `/opt/raphael-mapper`.

### Ansible & Playbooks

Deployment is managed from `homelab-iac`:

- **Mapper:** `deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` user, sets up the venv, and installs the systemd unit.
- **OtterWiki:** Deployed via its own playbook (referenced in `homelab-iac`), with the Git-backed `WIKI_REPO` initialized on the target host.

### SSH & Wiki Write Path

`wiki_write` communicates over SSH using a dedicated key (`SSH_KEY_PATH`) and user (`SSH_USER`) to `WIKI_HOST`. The remote command creates directories, decodes base64 content, writes the file, and runs `git add` + `git commit`—all in a single SSH session with a 15-second timeout.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for program analysis without executing it. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying systems using YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents (retrieved from a vector store) before generating a response, improving factual grounding. |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source code and documentation. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structured code summaries; "Surgeon" applies targeted edits based on those summaries. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults extracted from source code. |
| **systemd unit** | A configuration file telling systemd how to manage a service, timer, or other resource. |
| **HEAD SHA** | The unique hash of the latest Git commit on a branch, used to detect new changes. |
| **`PROJECT.yaml`** | A manifest file in a project repo that declares its wiki pages, source files, and metadata for automated curation. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:01 AM EST.*
