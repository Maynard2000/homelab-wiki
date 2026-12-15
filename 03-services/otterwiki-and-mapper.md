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

Both units are set to `enabled` (start on boot) and confirmed `running` in the infrastructure profile (`profile_infra.yaml`).

### OtterWiki — Curation Pipeline

The `curate_wiki` tool is the brain behind automated wiki maintenance. It operates in several stages:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares the current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. Changed files are queued (up to 50 pending).

2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests. Each manifest declares pages with slugs, titles, source files, and RAG queries. Archived projects are skipped.

3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health`. It reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and synthesizes a wiki page.

4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes to `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`. The tool enforces linting (`lint_markdown`, `lint_wiki_path`) before publishing.

5. **Glossary & Cross-Links** — After publishing, `linkify_markdown` and `rebuild_glossary` (from `_wiki_glossary`) add cross-links and maintain a glossary page.

The curation loop respects a `MAX_CYCLES_PER_COMMIT` of 2 and pauses when the user is active (`is_user_busy` checks for in-flight web tasks or recent activity within 20 seconds).

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It exposes a FastAPI app on port `8003`.

**Supported parsers:**

| Parser | Module | Technique |
|--------|--------|-----------|
| Python | `parsers/py_parser.py` | stdlib `ast` module |
| Web Contracts | (contract map) | route/endpoint extraction |
| Config Keys | (config map) | key-value discovery |

The Python parser uses the standard library's `ast` module to build a full syntax tree from source files, extracting imports, classes, functions, and call relationships. The Web Contract Map and Config Key Map provide structured views of API surfaces and configuration keys respectively.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | (via `homelab-iac`) | `orin-nano` |

The mapper playbook (`~/homelab-iac/deploy_mapper.yml`) provisions the install directory, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.

### Systemd Units

Both services use systemd for lifecycle management:

- **`otterwiki.service`** — runs the OtterWiki application on port `8080`, state `enabled`.
- **`raphael-mapper.service`** — runs the FastAPI app on port `8003`, state `enabled`.

Both are confirmed `running` in the detected-services section of `profile_infra.yaml`.

### Network & SSH Wiring

Raphael publishes wiki pages via SSH using a dedicated key (`SSH_KEY_PATH`) to `SSH_USER@WIKI_HOST`. The `wiki_write` tool constructs a remote command that creates directories, decodes base64 content, and commits to Git—all within a 15-second timeout. The `curate_wiki` tool lists remote pages with a separate SSH call (10-second timeout, `BatchMode=yes`, `ConnectTimeout=5`).

### State Management

Curation state persists at `~/.cache/raphael_wiki_state.json`, tracking:

- `repo_shas` — last-seen HEAD per repository
- `pending_files` — queued files awaiting curation
- `last_curated` — timestamps of last page synthesis
- `commit_fingerprint` — SHA1 of all HEADs combined, used to reset cycle counters on new commits
- `paused` — flag to halt curation

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic documentation. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — here used as a Git commit identifier (e.g., `git rev-parse HEAD` returns the current commit SHA). |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are retrieved from a vector store and injected into an LLM prompt to ground responses in factual data. |
| **LLM** | Large Language Model — the AI model (hosted on `agx-orin` or `z170n`) used to synthesize wiki page content from source code and RAG context. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks (`.yml`) describe desired system state declaratively. |
| **SSH**

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:49 PM EST.*
