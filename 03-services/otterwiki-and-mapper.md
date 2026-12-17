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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates in several phases:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. New commits produce a list of changed files queued as `pending_files` (capped at 50).

2. **LLM Synthesis** — `_wiki_planner.py` selects an available LLM endpoint (preferring `ORIN_LLM_URL` on `agx-orin`, falling back to `Z170N_LLM_URL` on `z170n`) by health-checking each. It reads source files (up to 4,500 chars each, redacted via `_exec.redact_text`), queries the RAG service for context, and generates Markdown page content.

3. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits it with author `Raphael <raphael@homelab.local>`. The tool enforces path linting (`lint_wiki_path`) and minimum content length (`lint_markdown`, 10 chars).

4. **State Management** — A JSON state file tracks `paused`, `pending_files`, `last_curated` timestamps, `repo_shas`, and a `commit_fingerprint` (SHA-1 of all HEADs). The curation loop is capped at `MAX_CYCLES_PER_COMMIT = 2` and respects a user-busy lock (`is_user_busy`) that checks active web tasks and a 20-second idle window.

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` installs to `/opt/raphael-mapper` inside an isolated Python `venv`. It runs under the unprivileged system user `raphael` (shell: `nologin`). The service exposes a FastAPI app on port `8003`.

**Supported parsers:**

| Parser | Module | Technique |
|--------|--------|-----------|
| Python | `parsers/py_parser.py` | stdlib `ast` module |
| Web Contracts | (contract map) | route/endpoint extraction |
| Config Keys | (key map) | YAML/INI key discovery |

The Python parser leverages the standard `ast` library to extract imports, classes, functions, and call graphs without executing any code. The Web Contract Map and Config Key Map provide structured views of API surfaces and configuration schemas respectively.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `~/homelab-iac/deploy_mapper.yml` | `orin-nano` |
| OtterWiki | managed via `homelab-iac` | `orin-nano` |

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — port `8080`, state `enabled` and `running`.
- **`raphael-mapper.service`** — port `8003`, state `enabled` and `running`. Runs as user `raphael` from `/opt/raphael-mapper`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). Raphael Mapper is accessed internally by Raphael's tooling at `http://192.168.1.116:8003`.

### SSH & Git Integration

The `wiki_write` tool connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. All wiki commits are authored as `Raphael <raphael@homelab.local>`. The `curate_wiki` tool also uses SSH to list remote pages (`find . -maxdepth 4 -name '*.md'`) for cross-linking and taxonomy management.

### Key Environment Variables

| Variable | Purpose |
|----------|---------|
| `ORIN_NANO_HOST` | `192.168.1.116` — target host |
| `MAPPER_PORT` | `8003` — mapper listen port |
| `WIKI_REPO` | Git repo path on `orin-nano` |
| `SSH_KEY_PATH` | SSH key for wiki writes |
| `ORIN_LLM_URL` | Primary LLM endpoint |
| `Z170N_LLM_URL` | Fallback LLM endpoint |
| `RAG_URL` | RAG service for context queries |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without execution. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit lifecycle (start, stop, enable on boot). |
| **Ansible** | An automation tool for configuration management and application deployment using YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store to provide context to an LLM. |
| **LLM** | Large Language Model — an AI model (

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:03 AM EST.*
