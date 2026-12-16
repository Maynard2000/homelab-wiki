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

### Raphael Mapper Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (`nologin`) |
| Framework | FastAPI |
| Ansible playbook | `homelab-iac/deploy_mapper.yml` |

The mapper supports a **Python parser** (`parsers/py_parser.py` via stdlib `ast`) that extracts imports, classes, functions, and call relationships. It also produces Web Contract Maps and Config Key Maps for broader project introspection.

### OtterWiki Curation Pipeline

The `curate_wiki` tool orchestrates automated documentation through several stages:

1. **Commit detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **LLM selection** — `_pick_llm_url` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) health endpoints, choosing whichever is reachable.
3. **RAG enrichment** — `query_rag` sends a query to the RAG service (`raphael-rag`, port `8002`) and retrieves top-k context hits.
4. **Page synthesis** — Changed files are read (redacted, truncated at 4500 chars), combined with RAG context, and passed to the LLM to generate Markdown.
5. **Publishing** — `wiki_write` base64-encodes the content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
6. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary page; `_wiki_architect` optimizes taxonomy.

State is persisted to `~/.cache/raphael_wiki_state.json` (pending files, last curated SHAs, cursor position). A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user sessions.

### Wiki Write Tool

`wiki_write` accepts `page` (relative path) and `content` (Markdown body). It validates the path via `lint_wiki_path` (no spaces allowed) and lints the Markdown for minimum length. The remote command creates parent directories, decodes the base64 payload, stages the file, and commits only if there's a diff.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |
| Raphael RAG | `8002` | HTTP |

All three are reachable on `orin-nano` at `192.168.1.116`. OtterWiki is fronted by `wiki.home` (DNS/reverse-proxy).

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — enabled, running. Serves the wiki on port `8080`.
- **`raphael-mapper.service`** — enabled, running. Runs the FastAPI app from `/opt/raphael-mapper` under the unprivileged `raphael` system user.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `venv`, installs dependencies, and configures the systemd unit.
- OtterWiki deployment is handled through the same `homelab-iac` inventory and playbook structure.

### SSH & Git Integration

The curation pipeline connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` (configured in `config.py`). All wiki writes go through `run_wiki_ssh`, which executes remote commands in `WIKI_REPO` with a 15-second timeout. Git commits are authored as `Raphael <raphael@homelab.local>` with the message format `Raphael: update <page>`.

### Project Discovery

Any repository containing a `PROJECT.yaml` under `SCAN_ROOTS` is automatically discovered. The manifest can define:

- `status` (active/archived)
- `domain` (default: `04-projects`)
- `pages` — each with `slug`, `title`, `files`, and `rag_query`

This allows new projects to be documented without manual wiki configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context from a vector store before LLM generation |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **systemd** | Linux init system and service manager; units define how daemons start/stop |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash used to detect new changes |
| **Scout & Surgeon** | Raphael's code-editing pipeline: Scout (mapper) inspects code cheaply, Surgeon makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their signatures |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **WIKI

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:17 AM EST.*
