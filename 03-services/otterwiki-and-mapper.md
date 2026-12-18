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

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares current `HEAD` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest can declare pages with slugs, titles, RAG queries, and associated source files.
3. **LLM Synthesis** — `_wiki_planner.py` selects an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/v1/health`. It reads source files (up to 4500 chars, redacted), queries the RAG service for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits as `Raphael <raphael@homelab.local>`.
5. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume flags. A work lock and user-busy check prevent curation during active Raphael sessions.

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). Supported parsers include:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call relationships.
- **Web Contract Maps** — parses route definitions and API contracts.
- **Config Key Maps** — extracts configuration keys and their usage.

The service is stateless: each request parses the target repository on-the-fly and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper system user | `raphael` (nologin) |
| Wiki systemd unit | `otterwiki.service` |
| Mapper systemd unit | `raphael-mapper.service` |

Both units are `enabled` and `running` per `profile_infra.yaml`. The Ansible playbook handles venv creation, file sync, and systemd registration for the mapper. OtterWiki is deployed separately via its own playbook in `homelab-iac`.

### Network & Access

- **OtterWiki** listens on port `8080`, reachable at `http://wiki.home`.
- **Raphael Mapper** listens on port `8003`, consumed internally by Raphael's tool chain.
- SSH access for wiki writes uses `SSH_KEY_PATH` and `SSH_USER` from `config.py`, targeting `WIKI_HOST`.

### Other Services on `orin-nano`

For context, `orin-nano` also hosts these Raphael-adjacent services:

| Service | Port | Unit |
|---------|------|------|
| `raphael-stt` | `8001` | `raphael-stt.service` |
| `raphael-rag` | `8002` | `raphael-rag.service` |
| `raphael-router` | `8085` | `raphael-router.service` |
| `raphael-tts` | `8880` | `raphael-tts.service` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's HTTP endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store to ground LLM responses in real data. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: Scout (lightweight AST inspection) then Surgeon (targeted edits), minimizing context usage. |
| **HEAD** | A Git pointer to the latest commit on the current branch, used here to detect new changes. |
| **SHA** | Secure Hash Algorithm — a unique identifier (e.g., `a1b2c3d`) for each Git commit. |
| **SSH** | Secure Shell — an encrypted protocol for remote command execution, used by `wiki_write` to publish pages. |
| **nologin** | A shell (`/usr/sbin/nologin`) that denies interactive login, used for service accounts that should never be logged into directly. |
| **PROJECT.yaml** | A manifest file in a repo declaring its wiki pages, source files, and metadata for automated curation. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:55 PM EST.*
