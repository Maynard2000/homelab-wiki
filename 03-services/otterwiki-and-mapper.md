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

The `curate_wiki` tool orchestrates the full documentation lifecycle:

1. **Commit Detection** — `_refresh_pending_commits` polls `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git HEAD` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` scans `~/` and `~/projects` for `PROJECT.yaml` manifests. Each manifest declares pages with slugs, source files, and RAG queries. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner.py` selects an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health`. It reads source files (up to 4,500 chars each, redacted via `_exec.redact_text`), queries the RAG service at `RAG_URL/search` for context, and synthesizes Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume flags. A threading lock (`_WORK_LOCK`) prevents concurrent curation cycles. The tool respects user activity via `is_user_busy()`, pausing when active web tasks exist or the user interacted within the last 20 seconds.

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It exposes a FastAPI app on port `8003`.

**Supported Parsers:**

| Parser | Module | Technique |
|--------|--------|-----------|
| Python | `parsers/py_parser.py` | stdlib `ast` module |
| Web Contracts | (contract map) | route/endpoint extraction |
| Config Keys | (config map) | key-value discovery |

The Python parser leverages the standard library's `ast` module to build syntax trees without executing code, extracting imports, classes, functions, and call relationships. The Web Contract Map and Config Key Map provide structured views of API surfaces and configuration files respectively.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | (managed in `homelab-iac`) | `orin-nano` |

The mapper playbook (`~/homelab-iac/deploy_mapper.yml`) provisions the install directory, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app on port `8003`, running as the `raphael` user.

Both are `enabled` for boot-time startup and confirmed `running` in infrastructure profiling.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

OtterWiki is accessible at `http://wiki.home:8080`. The mapper is queried internally by Raphael's tool chain at `localhost:8003` on `orin-nano`.

### SSH Publishing Flow

`wiki_write` uses `run_wiki_ssh` to execute a remote command chain on `orin-nano`:

```
mkdir -p → base64 decode → write file → git add → git commit
```

The SSH connection uses a dedicated key (`SSH_KEY_PATH`) and user (`SSH_USER`) targeting `WIKI_HOST`. A 15-second timeout guards each operation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used for static analysis without executing code. |
| **FastAPI** | A modern Python web framework for building APIs, used here for the mapper's HTTP interface. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks are YAML files describing desired system state. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store to give an LLM better context. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structured code summaries, "Surgeon" applies targeted edits. |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages. |
| **PROJECT.yaml** | A manifest file in a project directory declaring wiki pages, source files, and metadata for automated curation. |
| **SCAN_ROOTS** | Directories (`~/` and `~/projects`) that `curate_wiki` scans for `PROJECT.yaml` manifests. |
| **base64** | A binary-to-text encoding scheme used to safely transfer file content over SSH without shell-escaping

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:10 PM EST.*
