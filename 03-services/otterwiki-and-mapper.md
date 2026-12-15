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

The `curate_wiki` tool orchestrates a multi-step documentation loop:

1. **Commit detection** — `_refresh_pending_commits` compares `git_head` SHAs for `homelab-iac`, `lab-runner`, and any discovered project repos (those with a `PROJECT.yaml` under `SCAN_ROOTS`). Changed files are queued in a state file at `~/.cache/raphael_wiki_state.json`.
2. **LLM synthesis** — `_wiki_planner.py` picks an available LLM endpoint (preferring `ORIN_LLM_URL` on agx-orin, falling back to `Z170N_LLM_URL`), reads source files (capped at 4 500 chars each), and queries the RAG service (`raphael-rag` on port `8002`) for contextual hits.
3. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary page and `linkify_markdown` inserts cross-reference anchors across pages.

A user-busy guard (`is_user_busy`) pauses curation when active web tasks are running or the user has been active within the last 20 seconds.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless: each request supplies a repo path or URL, and the service returns a structured JSON summary. It supports Python parsing out of the box and is extensible via additional parser modules.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs `raphael-mapper` into `/opt/raphael-mapper`, creates venv, enables systemd unit |
| (OtterWiki playbook) | `orin-nano` | Provisions OtterWiki, configures `otterwiki.service` |

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — starts on boot (`enabled`), listens on `8080`.
- **`raphael-mapper.service`** — starts on boot (`enabled`), listens on `8003`, runs as the `raphael` system user.

### Network & Ports

OtterWiki is reachable at `http://wiki.home:8080` (typically behind a reverse proxy mapping `wiki.home` to port 80/443). The mapper is accessed internally at `http://orin-nano:8003` by Raphael's tools during code-analysis sessions. The `curate_wiki` pipeline also depends on `raphael-rag` (port `8002`) for semantic search hits that ground generated documentation.

### SSH Publishing Flow

`wiki_write` uses `run_wiki_ssh` with a dedicated SSH key (`SSH_KEY_PATH`) and user (`SSH_USER`) to connect to `WIKI_HOST`. The remote command creates parent directories, decodes the base64 payload, stages the file, and commits—making the entire publish path a single atomic SSH call with a 15-second timeout.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt to ground its answers. |
| **LLM** | Large Language Model — an AI model (e.g., Llama, Mistral) that generates text given a prompt. |
| **venv** | Python virtual environment — an isolated directory containing a Python interpreter and packages, preventing dependency conflicts. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution. |
| **systemd** | The init system and service manager on most Linux distros; manages starting, stopping, and monitoring daemons. |
| **Ansible** | An automation tool that provisions and configures servers using declarative YAML playbooks. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for the mapper due to its async support and automatic docs. |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured summary of configuration keys, their sources, and default values found in a codebase. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: *Scout* (lightweight AST/mapper queries to understand code) then *Surgeon* (targeted edits informed by that understanding). |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`PROJECT.yaml`** | A manifest file in a project directory that declares wiki page slugs, source files, and RAG queries for automated curation. |
| **`curate_wiki`** | The Raphael tool that watches repos for changes, synthesizes wiki pages via LLM + RAG, and publishes them to OtterWiki. |
| **`wiki_write`** | The Raphael tool that creates or updates a single

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:05 AM EST.*
