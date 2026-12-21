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

The `curate_wiki` tool orchestrates automated documentation. Its workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` (home dir + `~/projects`) that contains a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest declares `pages` with slugs, titles, RAG queries, and source file lists.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (tries `ORIN_LLM_URL` first, falls back to `Z170N_LLM_URL`) and synthesizes page content from source files and RAG hits.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits it as `Raphael: update <page>`.
5. **State Tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume status. A fingerprint of all repo HEADs detects new commits and resets the cycle counter (`MAX_CYCLES_PER_COMMIT = 2`).

The tool also supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`.

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It supports:

- **Python parser** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — parses route definitions and API contracts.
- **Config Key Map** — extracts configuration keys and their usage.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper system user | `raphael` (nologin) |
| Wiki systemd unit | `otterwiki.service` |
| Mapper systemd unit | `raphael-mapper.service` |

Both services are `enabled` at boot. The Ansible playbooks in `homelab-iac` handle idempotent deployment—installing dependencies, configuring the venv, and managing systemd unit files.

### Network & Access

- **OtterWiki** is reachable at `http://wiki.home:8080` (typically reverse-proxied to `wiki.home` on port 80).
- **Raphael Mapper** listens on `http://orin-nano:8003` and is consumed internally by Raphael's tool chain—no external access needed.
- `wiki_write` communicates over SSH using `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` from `config.py`, with a 15-second timeout.
- `curate_wiki` queries the RAG service (`RAG_URL`) for context retrieval and uses `urllib` to health-check LLM endpoints before synthesis.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki UI & Git backend |
| Raphael Mapper | `8003` | AST & contract parsing |
| Raphael RAG | `8002` | Vector search for curation |
| Raphael Router | `8085` | Request routing |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and auto-generated docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks (`.yml`) describe desired state declaratively. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate an answer. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: *Scout* uses the mapper to understand code structure cheaply; *Surgeon* makes targeted edits. |
| **Web Contract Map** | A structured summary of API routes, methods, and expected request/response shapes extracted from source code. |
| **Config Key Map** | An extracted inventory of configuration keys (env vars, YAML keys) and where they're referenced in code. |
| **`PROJECT.yaml`** | A manifest file in a repo that declares project metadata, wiki page slugs, source files, and RAG queries for automated curation. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`nologin`** | A shell that denies interactive login, used for service accounts that should never be accessed directly. |
| **Idempotent** | An operation that produces the same result whether run once or multiple times—key to reliable

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:59 PM EST.*
