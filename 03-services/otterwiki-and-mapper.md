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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates in several stages:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. New commits produce a list of changed files queued as `pending_files` (capped at 50).

2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests. Each manifest declares `pages` with slugs, titles, source files, and optional RAG queries. Archived projects are skipped.

3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/v1/health`. It reads source files (up to 4,500 chars each, redacted via `_exec.redact_text`), queries the RAG service for context, and synthesizes Markdown content.

4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits it as user `Raphael <raphael@homelab.local>`. The tool enforces a minimum of 10 characters and validates paths via `lint_wiki_path`.

5. **Glossary & Cross-Links** — After publishing, `_wiki_glossary` rebuilds a glossary page and `linkify_markdown` inserts cross-reference anchors across pages.

The curation loop respects a user-busy check (`is_user_busy`): if Raphael has active web tasks or was recently active (within 20 seconds), curation pauses to avoid resource contention. A maximum of 2 curation cycles run per commit fingerprint.

### Raphael Mapper — Parsers & Endpoints

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It exposes a FastAPI REST interface on port `8003` with the following parser modules:

| Parser | Module | Extracts |
|--------|--------|----------|
| Python | `parsers/py_parser.py` | AST: imports, classes, functions, call graphs |
| Web Contracts | (contract checker) | Route maps, endpoint signatures |
| Config Keys | (key map) | Configuration key/value inventory |

The mapper is **stateless**—it parses repositories on demand and returns structured JSON. No database or persistent cache is involved.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | (managed in `homelab-iac`) | `orin-nano` |

The mapper playbook installs the venv, copies source to `/opt/raphael-mapper`, creates the `raphael` system user, and enables the systemd unit.

### Systemd Units

Both services use systemd for lifecycle management:

- **`otterwiki.service`** — runs the OtterWiki server on port `8080`, serving the Git-backed Markdown repository.
- **`raphael-mapper.service`** — runs the FastAPI app (via uvicorn) on port `8003`.

Both are `enabled` at boot and confirmed `running` in infrastructure profiling.

### Network & SSH Wiring

Raphael's curation tools connect to `orin-nano` via SSH using a dedicated key (`SSH_KEY_PATH`) and user (`SSH_USER`). The `wiki_write` tool uses `run_wiki_ssh` with a 15-second timeout. Remote page listing (`_list_remote_pages`) uses `BatchMode=yes` and a 5-second connect timeout to avoid hanging.

The mapper is accessed locally on `orin-nano` at `http://localhost:8003` by Raphael's Scout & Surgeon pipeline—no external exposure is required.

### Key Paths

| Item | Path |
|------|------|
| Wiki repo (remote) | `WIKI_REPO` on `orin-nano` |
| Mapper install | `/opt/raphael-mapper` |
| Curation state | `~/.cache/raphael_wiki_state.json` |
| IaC repo | `~/homelab-iac` |
| Runner repo | `~/lab-runner` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **FastAPI** | A modern Python web framework for building REST APIs with automatic docs and validation |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit (short hex string) |
| **RAG** | Retrieval-Augmented Generation — querying a vector database for context before LLM generation |
| **LLM** | Large Language Model — AI model used for text synthesis (e.g., GPT, Llama) |
| **systemd** | Linux init system that manages service lifecycle (start, stop, restart, enable) |
| **Ansible** | Automation tool for configuring and deploying software across servers via YAML playbooks |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout (analyze via mapper) then Surgeon (apply targeted edits) |
| **Web Contract Map** | A structured

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:49 AM EST.*
