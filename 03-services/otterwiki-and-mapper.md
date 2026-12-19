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

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` (`~/` and `~/projects/`), reads each `PROJECT.yaml`, and extracts page slugs, titles, RAG queries, and source file lists. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint (tries `ORIN_LLM_URL` first, falls back to `Z170N_LLM_URL`), reads source files (redacted, truncated at 4 500 chars), and queries the RAG service for context.
4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State & Throttling** — State persists in `~/.cache/raphael_wiki_state.json`. A work lock and `is_user_busy()` check prevent curation while the user has active tasks. Each commit triggers at most `MAX_CYCLES_PER_COMMIT` (2) synthesis passes.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless—it parses on request and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` provisions the `venv`, copies source, creates the `raphael` system user, and installs `raphael-mapper.service`.
- **OtterWiki:** Deployed via its own Ansible role in `homelab-iac`; the `otterwiki.service` unit manages the process.

### Systemd Units

Both services use standard systemd units:

```
# raphael-mapper.service (conceptual)
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn ...
User=raphael
```

```
# otterwiki.service
# Runs on port 8080, managed by systemd
```

Both are `enabled` and `running` per `profile_infra.yaml` detection results.

### Port Map (orin-nano)

| Service | Port | State |
|---------|------|-------|
| OtterWiki | `8080` | running |
| Raphael Mapper | `8003` | running |
| Raphael RAG | `8002` | running |
| Raphael Router | `8085` | running |

### SSH Publishing Path

`wiki_write` connects via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. The remote command creates directories, decodes base64 content, stages the file, and commits—only if `git diff --cached` shows changes. Timeout is 15 seconds.

### Wiki Read Path

`wiki_read` and `_list_remote_pages` use the same SSH credentials to list or fetch Markdown pages from `WIKI_REPO`, enabling Raphael to review existing documentation before curating updates.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages startup, restarts, and logging for services. |
| **Ansible** | An automation tool that provisions and configures servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a vector store before generating a response. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: *Scout* uses the mapper to understand code structure cheaply; *Surgeon* makes targeted edits. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected request/response shapes extracted from source code. |
| **Config Key Map** | A structured summary of configuration keys, their sources, and default values extracted from source code. |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages; every write is a Git commit. |
| **PROJECT.yaml** | A manifest file in a project directory that declares wiki page slugs, source files, and RAG queries for automated curation. |
| **SCAN_ROOTS** | The filesystem directories (`~/`, `~/projects/`) that `curate_wiki` walks to discover projects with `PROJECT.yaml` files. |
| **base64** | A binary-to-text encoding scheme used to safely transfer file content over SSH without shell-escaping issues. |
| **system user** | A non-login account created for running a service securely; `nologin` shell prevents interactive access. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:02 AM EST.*
