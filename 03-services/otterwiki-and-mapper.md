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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits()` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares the current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. New commits produce a list of changed files.
2. **Project Discovery** — `_discover_project_repos()` walks `SCAN_ROOTS` for `*/PROJECT.yaml` manifests. Each manifest declares a `slug`, `title`, `rag_query`, and list of source `files`. Archived projects (`status: archived`) are skipped.
3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health` on each. It queries the RAG service (`raphael-rag` on port `8002`) for context, reads source files via `read_safe()` (capped at 4,500 chars with redaction), and synthesizes Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Throttling** — A work lock (`_WORK_LOCK`) and `is_user_busy()` check prevent curation from competing with active user tasks. The daemon pauses if the user has pending tasks or was active within the last 20 seconds.

State is persisted in `~/.cache/raphael_wiki_state.json`, tracking `pending_files`, `last_curated` timestamps, `repo_shas`, and a `commit_fingerprint` to reset cycle counters on new commits.

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It exposes a FastAPI app on port `8003`.

**Supported Parsers:**

| Parser | Module | Technique |
|--------|--------|-----------|
| Python | `parsers/py_parser.py` | stdlib `ast` module |
| Web Contracts | (contract map) | route/endpoint extraction |
| Config Keys | (config map) | key-value extraction |

The Python parser uses the standard library `ast` module to build a full AST from source files, extracting imports, classes, functions, and call graphs. The Web Contract Map and Config Key Map provide structured views of API surfaces and configuration schemas respectively.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | (managed in `homelab-iac`) | `orin-nano` |

The mapper playbook (`~/homelab-iac/deploy_mapper.yml`) provisions the `/opt/raphael-mapper` directory, sets up the Python venv, creates the `raphael` system user, and installs the systemd unit.

### Systemd Units

Both services use systemd for lifecycle management:

- **`otterwiki.service`** — runs the OtterWiki application on port `8080`, state `enabled`.
- **`raphael-mapper.service`** — runs the FastAPI app on port `8003`, state `enabled`.

### Port Map (orin-nano)

| Service | Port | State |
|---------|------|-------|
| OtterWiki | `8080` | running |
| Raphael Mapper | `8003` | running |
| Raphael RAG | `8002` | running |
| Raphael Router | `8085` | running |

### SSH & Wiki Write Path

`wiki_write` connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from config. The remote command creates directories as needed, decodes the base64 payload into `WIKI_REPO/<page>`, stages it with `git add`, and commits only if the diff is non-empty (`git diff --cached --quiet`). The timeout is 15 seconds.

### LLM & RAG Dependencies

The curation pipeline depends on two other services on the network:

- **`raphael-rag`** (port `8002`) — queried via `POST /search` with a JSON payload `{"query": "...", "top_k": 5}`. Returns ranked text chunks used as grounding context.
- **LLM endpoints** — `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), health-checked before use. The planner picks the first healthy endpoint.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a knowledge base and feeds them to an LLM to ground its responses. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool that provisions and configures servers using declarative YAML playbooks. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:18 AM EST.*
