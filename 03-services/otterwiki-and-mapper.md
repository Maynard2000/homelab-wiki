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

The `curate_wiki` tool orchestrates automated documentation through several stages:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest declares `pages` with slugs, titles, source files, and RAG queries.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health`. It reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume flags. A work lock and user-busy check prevent curation during active sessions.

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). Supported parsers include:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call relationships.
- **Web Contract Map** — parses route definitions and API contracts.
- **Config Key Map** — extracts configuration keys and their usage.

The service is deployed via the Ansible playbook `~/homelab-iac/deploy_mapper.yml`.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is accessed internally by Raphael's tooling on `localhost:8003`.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app on port `8003`, running as the `raphael` user from `/opt/raphael-mapper`.

Both are `enabled` at boot and confirmed `running` in infrastructure profiling.

### Ansible Playbooks

- **Mapper deployment:** `homelab-iac/deploy_mapper.yml` provisions the venv, copies source, and enables the systemd unit.
- **Wiki infrastructure:** managed through `homelab-iac` playbooks targeting `orin-nano`.

### SSH Publishing Path

`wiki_write` connects to `orin-nano` via SSH using a configured key (`SSH_KEY_PATH`) and user (`SSH_USER`). It creates directories as needed, writes the Markdown file, stages it with `git add`, and commits only if the diff is non-empty (`git diff --cached --quiet` guard).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's HTTP endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management, used here to deploy services declaratively. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store to ground LLM outputs in real data. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (lightweight AST inspection) then Surgeon (targeted edits), minimizing token usage. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`PROJECT.yaml`** | A manifest file in a project directory declaring wiki pages, source files, and metadata for automated curation. |
| **`nologin`** | A shell that denies interactive login, used for service accounts that should never be accessed directly. |
| **`git_head`** | The SHA hash of the latest commit on a branch, used to detect new changes since last scan. |
| **`profile_infra.yaml`** | An infrastructure profiling file that records detected services, ports, and their running/enabled state. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:26 AM EST.*
