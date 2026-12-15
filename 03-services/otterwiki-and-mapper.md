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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection:** `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any project directory containing a `PROJECT.yaml` under `SCAN_ROOTS` (`~/` and `~/projects`). It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files. A fingerprint hash detects new commits and resets the cycle counter.

2. **Project Discovery:** `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests. Each manifest declares a `slug`, `title`, `rag_query`, and list of source `files`. Archived projects (`status: archived`) are skipped.

3. **LLM Synthesis:** `_wiki_planner.py` picks an available LLM endpoint by health-checking `ORIN_LLM_URL` (agx-orin) then `Z170N_LLM_URL` (z170n). It reads source files (up to 4,500 chars each, redacted via `_exec.redact_text`), queries the RAG service for context, and generates structured Markdown.

4. **Publishing:** `wiki_write` accepts a `page` path and `content` string, validates them via `lint_wiki_path` and `lint_markdown` (minimum 10 chars), base64-encodes the body, and SSHes into `orin-nano` to write the file into `WIKI_REPO`, then commits with author `Raphael <raphael@homelab.local>`.

5. **State Management:** All curation state persists to `~/.cache/raphael_wiki_state.json`, tracking `pending_files` (capped at 50), `last_curated` timestamps, `repo_shas`, and a `paused` flag. A `_WORK_LOCK` threading lock prevents concurrent runs. The daemon respects user activity via `is_user_busy()`—if any web task is in-flight or the user was active within the last 20 seconds, curation yields.

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` installs to `/opt/raphael-mapper` in an isolated Python `venv`. It runs under the unprivileged `raphael` system user (`nologin` shell). The service exposes a FastAPI app on port `8003`.

**Supported parsers:**

- **Python** (`parsers/py_parser.py` via stdlib `ast`): extracts imports, classes, functions, and call relationships from `.py` files.
- **Web Contract Map:** parses route definitions and API contracts.
- **Config Key Map:** extracts configuration keys and their values from config files.

The mapper is stateless—it parses repositories on demand and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | managed via `homelab-iac` | `orin-nano` |

The mapper playbook (`~/homelab-iac/deploy_mapper.yml`) provisions the install directory, creates the `venv`, sets up the systemd unit, and starts the service.

### Systemd Units

Both services use systemd units declared in `profile_infra.yaml`:

- **`otterwiki.service`** — port `8080`, state `enabled`
- **`raphael-mapper.service`** — port `8003`, state `enabled`

### Port Map (orin-nano)

| Service | Port | State |
|---------|------|-------|
| OtterWiki | `8080` | running |
| Raphael Mapper | `8003` | running |
| Raphael RAG | `8002` | running |
| Raphael Router | `8085` | running |

### SSH Publishing Path

`wiki_write` connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from config. The remote command creates directories as needed (`mkdir -p`), decodes the base64 payload into the target `.md` file, stages it with `git add`, and commits if the diff is non-empty. The timeout is 15 seconds.

### Wiki Read Path

`wiki_read` and `_list_remote_pages` also use SSH to list and retrieve Markdown files from `WIKI_REPO`, enabling the curation pipeline to compare remote pages against locally generated content.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for program analysis without executing it. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying software; playbooks are YAML files describing desired system state. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a knowledge base before asking an LLM to generate an answer, improving accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on agx-orin or z170n) used to synthesize wiki content from source code. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structured code summaries, "Surgeon" applies targeted

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:59 PM EST.*
