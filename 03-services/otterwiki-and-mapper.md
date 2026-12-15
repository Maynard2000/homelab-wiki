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

The `curate_wiki` tool orchestrates automated page creation through several stages:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`.
2. **File Discovery** — `git_changed_files` runs `git log --name-only` to collect changed files since the last known SHA, capped at 15 commits per query.
3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint (preferring `ORIN_LLM_URL` on `agx-orin`, falling back to `Z170N_LLM_URL` on `z170n`) by health-checking each. It queries the RAG service (`raphael-rag` on port `8002`) for context, reads source files (up to 4,500 chars each, redacted), and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across all pages. `_wiki_architect` can optimize taxonomy via `reorganize`.

State is persisted in `~/.cache/raphael_wiki_state.json` with fields: `paused`, `pending_files` (max 50), `last_curated`, `cursor`, `tracks`, and `repo_shas`. The curation loop respects a `MAX_CYCLES_PER_COMMIT` of 2 and pauses when the user is active (checked via `is_user_busy`).

### Raphael Mapper — Parsers & Endpoints

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It exposes FastAPI endpoints that accept a repo path and return structured maps:

| Parser | Module | Output |
|--------|--------|--------|
| Python AST | `parsers/py_parser.py` (stdlib `ast`) | Imports, classes, functions, call graph |
| Web Contract Map | Built-in | Route definitions, request/response shapes |
| Config Key Map | Built-in | Config keys, defaults, usage sites |

The service is stateless—each request parses the target files fresh, returning compact JSON summaries.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs `raphael-mapper` to `/opt/raphael-mapper`, creates venv, configures systemd unit |
| (OtterWiki playbook) | `orin-nano` | Provisions OtterWiki, sets up `WIKI_REPO` Git directory |

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — runs the OtterWiki application on port `8080`.
- **`raphael-mapper.service`** — runs the FastAPI app on port `8003` under the `raphael` user.

Both are `enabled` at boot.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (used by curation) |

OtterWiki is reachable at `http://wiki.home` (resolved via local DNS). The mapper is accessed internally by Raphael's tooling—no external DNS entry needed.

### SSH & Git Integration

`wiki_write` connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. All wiki commits are authored as `Raphael <raphael@homelab.local>`. The `WIKI_REPO` path is defined in `_wiki_guard.py` and shared across `wiki_write`, `wiki_read`, and `wiki_manage`.

### Related Services on `orin-nano`

The `profile_infra.yaml` inventory shows additional Raphael services co-located on the same host:

| Service | Port | Unit |
|---------|------|------|
| Raphael STT | `8001` | `raphael-stt.service` |
| Raphael RAG | `8002` | `raphael-rag.service` |
| Raphael Router | `8085` | `raphael-router.service` |
| Raphael TTS | `8880` | `raphael-tts.service` |

These form the full Raphael runtime stack; OtterWiki and the mapper are the documentation and code-intelligence pillars within it.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given retrieved context (from a vector store) before generating a response. `raphael-rag` on port `8002` serves this role. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:18 PM EST.*
