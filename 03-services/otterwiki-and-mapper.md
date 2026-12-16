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

The `curate_wiki` tool orchestrates a multi-stage pipeline:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **LLM Synthesis** — `_wiki_planner.py` selects an available LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL` via health-check), reads source files (up to 4,500 chars each, redacted), queries RAG for context, and generates Markdown.
3. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page; `_wiki_architect` optimizes taxonomy via `load_manifest`.

State persists in `~/.cache/raphael_wiki_state.json`. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active Raphael sessions.

### Raphael Mapper — Parsers & Endpoints

| Parser | Source | Extracts |
|--------|--------|----------|
| Python (`py_parser.py`) | stdlib `ast` | Imports, classes, functions, call graphs |
| Web Contract Map | HTTP/route files | Endpoints, methods, contracts |
| Config Key Map | YAML/JSON configs | Keys, values, structure |

The mapper runs under an unprivileged system user `raphael` (`nologin` shell) with an isolated Python `venv` at `/opt/raphael-mapper`.

## Deployment & Wiring

### Systemd Units

Both services are managed by systemd on `orin-nano`:

- **`otterwiki.service`** — listens on port `8080`, state `enabled`.
- **`raphael-mapper.service`** — listens on port `8003`, state `enabled`.

### Ansible Playbooks

- **Mapper deployment:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the `venv`, and installs the systemd unit.
- **OtterWiki:** deployed via the standard `homelab-iac` playbook suite.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Raphael's `wiki_write` tool connects via SSH (key-based auth using `SSH_KEY_PATH`) to `SSH_USER@WIKI_HOST` and writes directly into the `WIKI_REPO` directory. The `curate_wiki` tool also uses SSH to list remote pages (`find . -name '*.md'`) for reconciliation.

### Key Paths

| Item | Path |
|------|------|
| Wiki repo (remote) | `WIKI_REPO` on `orin-nano` |
| Mapper install | `/opt/raphael-mapper` |
| Curation state | `~/.cache/raphael_wiki_state.json` |
| IaC playbooks | `~/homelab-iac/` |
| Runner tools | `~/lab-runner/` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's HTTP endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks are YAML files describing desired system state. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt to ground responses. |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source code and context. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structured code summaries; "Surgeon" applies targeted edits based on those summaries. |
| **SSH** | Secure Shell — encrypted remote-access protocol used by `wiki_write` to push Markdown files to `orin-nano`. |
| **Git-backed wiki** | A wiki whose pages are stored in a Git repository, providing full version history, diffing, and rollback. |
| **`PROJECT.yaml`** | A manifest file in a project directory that declares wiki page slugs, source files, and RAG queries for automated curation. |
| **`nologin`** | A shell (`/usr/sbin/nologin`) that denies interactive login, used for service accounts that should never be accessed directly. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:31 AM EST.*
