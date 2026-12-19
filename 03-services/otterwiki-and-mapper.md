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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates as a background daemon with the following workflow:

1. **Commit Detection:** `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares the current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json` and collects changed file paths.
2. **Project Discovery:** `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests. Each manifest declares a `slug`, `title`, `rag_query`, and list of `files` to read. Archived projects (`status: archived`) are skipped.
3. **LLM Synthesis:** `_wiki_planner.py` picks an available LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL`) by health-checking `/health` on each. It reads source files (up to 4,500 chars each, redacted via `_exec.redact_text`), queries the RAG service for context, and generates Markdown.
4. **Publishing:** `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Throttling:** A `_WORK_LOCK` prevents concurrent runs. `is_user_busy()` pauses curation when active Raphael tasks exist or the user has been active within the last 20 seconds. `MAX_CYCLES_PER_COMMIT` caps processing at 2 cycles per commit fingerprint.

State is persisted in `~/.cache/raphael_wiki_state.json` with fields: `paused`, `pending_files`, `last_curated`, `cursor`, `tracks`, and `repo_shas`.

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It exposes a FastAPI application on port `8003`.

**Supported Parsers:**

| Parser | Module | Technique |
|--------|--------|-----------|
| Python | `parsers/py_parser.py` | stdlib `ast` module |
| Web Contracts | (contract map) | route/endpoint extraction |
| Config Keys | (key map) | config file key discovery |

The Python parser leverages the standard library's `ast` module to build a full Abstract Syntax Tree from source files, extracting imports, class definitions, function signatures, and call relationships. The Web Contract Map and Config Key Map provide structured views of API surfaces and configuration schemas respectively.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | (managed in `homelab-iac`) | `orin-nano` |

The mapper playbook (`~/homelab-iac/deploy_mapper.yml`) provisions the `/opt/raphael-mapper` directory, creates the `raphael` system user, sets up the Python virtual environment, and installs the systemd unit.

### Systemd Units

Both services use systemd units configured as `enabled`:

- **`otterwiki.service`** — binds port `8080`, serves the Git-backed wiki at `http://wiki.home`.
- **`raphael-mapper.service`** — binds port `8003`, runs the FastAPI application from `/opt/raphael-mapper`.

### Network & SSH Wiring

`wiki_write` communicates with `orin-nano` via SSH using `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` from `config.py`. The remote command creates directories, decodes base64 content, and runs `git add`/`git commit` inside `WIKI_REPO`. The `curate_wiki` tool also uses SSH to list remote pages (`_list_remote_pages`) for taxonomy reconciliation.

The mapper is accessed locally on `orin-nano` at `http://localhost:8003` by Raphael's tool runtime—no external exposure is required.

### Related Services on `orin-nano`

From `profile_infra.yaml`, `orin-nano` also hosts:

| Service | Port | Unit |
|---------|------|------|
| `raphael-router` | `8085` | `raphael-router.service` |
| `raphael-tts` | `8880` | `raphael-tts.service` |
| `raphael-stt` | `8001` | (detected running) |
| `raphael-rag` | `8002` | (detected running) |
| `qdrant` | `6333` | (detected running) |
| `nfs-server` | `2049` | (detected running) |

The RAG service (`raphael-rag` on `8002`) is queried by `_wiki_planner.py` via `query_rag()` to enrich wiki page generation with semantic search results.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for program analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic documentation. |
| **SHA** | Secure Hash Algorithm — here refers to a Git commit hash (e.g., `a1b2c3d`) that uniquely identifies a repository state. |
| **venv** | Python Virtual Environment — an

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:21 AM EST.*
