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

Both units are set to `enabled` (start on boot) and confirmed `running` in the `profile_infra.yaml` detected-services list.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates a multi-step pipeline:

1. **Commit detection** — `_refresh_pending_commits` compares `git_head` SHAs across `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. Changed files are queued (up to 50 pending).
2. **LLM selection** — `_pick_llm_url` health-checks `ORIN_LLM_URL` (agx-orin) then `Z170N_LLM_URL` (z170n), picking the first responsive endpoint.
3. **RAG enrichment** — `query_rag` hits the RAG service (`raphael-rag`, port `8002`) for contextual hits before synthesis.
4. **Page synthesis** — `_wiki_planner` reads source files (up to 4500 chars, redacted), generates Markdown, and cross-links via `_wiki_glossary`.
5. **Publishing** — `wiki_write` base64-encodes the page, SSHes into `orin-nano`, writes to `WIKI_REPO`, and commits as `Raphael <raphael@homelab.local>`.

State is persisted at `~/.cache/raphael_wiki_state.json`. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user sessions.

### Raphael Mapper — Deployment Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `deploy_mapper.yml` |

The mapper supports a Python parser (`parsers/py_parser.py` via stdlib `ast`) that extracts imports, classes, functions, and call relationships. It is entirely stateless—no database, no cache—making it safe to restart at any time.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is accessed internally by Raphael's tool layer on port `8003`.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process; `enabled` and `running`.
- **`raphael-mapper.service`** — manages the FastAPI app under the `raphael` system user; `enabled` and `running`.

### Ansible Playbooks

Deployment is driven from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs the systemd unit, and starts the service.
- OtterWiki is similarly managed through `homelab-iac` playbooks and registered in `profile_infra.yaml` under the `orin-nano` services block.

### Wiki Write Flow (SSH)

The `wiki_write` tool executes a remote command chain over SSH:

```
mkdir -p $WIKI_REPO/<dir> && echo <b64> | base64 -d > $WIKI_REPO/<page> &&
cd $WIKI_REPO && git add <page> && git commit -m "Raphael: update <page>"
```

This ensures every wiki edit is atomic, version-controlled, and attributable.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before an LLM generates a response, improving accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on agx-orin or z170n) used to synthesize wiki content from source code. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution, used by `wiki_write` to push pages to `orin-nano`. |
| **systemd** | The init system and service manager on Linux; manages lifecycle (start/stop/restart/enable) of long-running services. |
| **Ansible** | An automation tool that provisions and configures servers using declarative YAML playbooks. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" uses the mapper to understand code structure cheaply; "Surgeon" makes targeted edits. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted by the mapper. |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults extracted from config files. |
| **`PROJECT.yaml`** | A manifest file in a repo that declares which files to scan and what wiki pages to generate for that project. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`nologin`** | A shell assigned to service accounts that prevents interactive login, improving security. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:40 PM EST.*
