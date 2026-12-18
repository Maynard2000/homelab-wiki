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

The `curate_wiki` tool orchestrates a multi-step documentation loop:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest declares `pages` with slugs, titles, source files, and RAG queries.
3. **LLM Synthesis** — `_wiki_planner` picks a healthy LLM endpoint (tries `agx-orin` first, falls back to `z170n`), reads source files (redacted, max 4500 chars), queries the RAG service for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across pages.

State is persisted in `~/.cache/raphael_wiki_state.json` (pending files, repo SHAs, pause flag). A work lock and user-busy check prevent curation during active sessions.

### Raphael Mapper — Parsers & Endpoints

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). Key parsers:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — identifies API routes and contracts.
- **Config Key Map** — surfaces configuration keys across files.

The service is stateless: each request parses the target repo on-the-fly and returns structured JSON.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper system user | `raphael` (nologin) |
| Wiki systemd unit | `otterwiki.service` |
| Mapper systemd unit | `raphael-mapper.service` |

Both units are `enabled` and `running` per `profile_infra.yaml`.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki UI & Git backend |
| Raphael Mapper | `8003` | AST / contract parsing |
| Raphael RAG | `8002` | Vector search |
| Raphael Router | `8085` | Request routing |

### Wiki Write Flow

`wiki_write` accepts `page` (relative path) and `content` (Markdown). It validates the path via `lint_wiki_path`, lints the Markdown (minimum 10 chars), base64-encodes the body, and executes a remote SSH command that creates directories, writes the file, and commits to Git. The tool returns a confirmation with the published URL.

### Curation Actions

`curate_wiki` supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. The `pause`/`resume` actions toggle the `paused` flag in the state file, allowing manual override of the automated loop.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and injects them into an LLM prompt to ground responses in real data. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic OpenAPI docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An agentless automation tool used here to deploy and configure services across the homelab via YAML playbooks. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: *Scout* uses the mapper to gather structured context cheaply; *Surgeon* applies targeted edits based on that context. |
| **Git-backed wiki** | A wiki where every page is a Markdown file in a Git repo, giving full version history, diffing, and rollback for free. |
| **PROJECT.yaml** | A manifest file in a repo that declares project metadata, wiki page slugs, source files, and RAG queries for automated curation. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected request/response shapes extracted from source code. |
| **Config Key Map** | A structured inventory of configuration keys found across source files, useful for auditing and refactoring. |
| **SSH** | Secure Shell — the protocol used by `wiki_write` to remotely write and commit files on `orin-nano`. |
| **base64** | A binary-to-text encoding scheme used to safely transmit Markdown content over SSH without shell-escaping issues. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:26 AM EST.*
