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

The `curate_wiki` tool orchestrates an automated documentation loop:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares current `HEAD` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest declares `pages` with slugs, titles, RAG queries, and source file lists.
3. **LLM Synthesis** — `_wiki_planner` picks a healthy LLM endpoint (preferring `agx-orin`, falling back to `z170n`) and generates page content from source files and RAG hits.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds glossary anchors and linkifies markdown across pages.

State persists in `~/.cache/raphael_wiki_state.json`. A work lock and user-busy check (`is_user_busy`) prevent curation from competing with active user tasks.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper exposes endpoints that accept a repo path and return structured JSON: AST summaries (classes, functions, imports, call graphs), Web Contract Maps (route definitions), and Config Key Maps (environment/config variable references). It is entirely stateless—no database, no caching layer.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on the `192.168.1.x` LAN. OtterWiki is fronted at `http://wiki.home` via DNS/reverse-proxy.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they survive reboots. The mapper runs under the unprivileged `raphael` system account.

### Ansible & Playbooks

Deployment is driven from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `venv`, installs dependencies, and enables the systemd unit.
- **OtterWiki** — deployed via its own Ansible role within `homelab-iac` (standard OtterWiki installation with Git backend pointed at `WIKI_REPO`).

### SSH Publishing Path

`wiki_write` connects via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. The remote command creates directories, decodes base64 content, stages the file, and commits—only if `git diff --cached` shows changes. This idempotent approach avoids empty commits.

### Curation Triggers

`curate_wiki` runs as a daemon (`_DAEMON_STARTED` flag) and respects a `MAX_CYCLES_PER_COMMIT` limit of 2 to prevent runaway loops. It can be controlled via actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, `prune`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **SHA** | Secure Hash Algorithm — here refers to a Git commit hash (unique identifier) |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents to ground LLM output |
| **LLM** | Large Language Model — the AI model used to synthesize wiki page content |
| **systemd** | Linux init system that manages services (start, stop, enable on boot) |
| **Ansible** | Automation tool for configuring and deploying servers via YAML playbooks |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **base64** | Encoding scheme converting binary/text to ASCII-safe strings for safe transfer |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze) then Surgeon (surgical edits) |
| **Web Contract Map** | A structured summary of HTTP routes, methods, and handlers in a web app |
| **Config Key Map** | A structured inventory of environment variables and config keys a project uses |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`PROJECT.yaml`** | A manifest file in a project repo declaring wiki pages, source files, and metadata for curation |
| **`SCAN_ROOTS`** | Directory paths (`~`, `~/projects`) that `curate_wiki` scans for `PROJECT.yaml` manifests |
| **Daemon** | A background process that runs continuously without user interaction |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:23 AM EST.*
