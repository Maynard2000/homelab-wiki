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

The `curate_wiki` tool orchestrates a multi-step pipeline:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's current `HEAD` against the last-known SHA and collects changed file paths.
2. **Page Planning** — `_wiki_planner` discovers project manifests, reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and synthesizes a subject/title for each wiki page.
3. **LLM Synthesis** — The planner picks an available LLM endpoint (`ORIN_LLM_URL` on `agx-orin` or `Z170N_LLM_URL` on `z170n`) via health-check probing, then generates Markdown content.
4. **Publishing** — `wiki_write` base64-encodes the content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits it with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across pages.

State is persisted in `~/.cache/raphael_wiki_state.json`, tracking pending files, last-curated timestamps, and a commit fingerprint. The tool respects a `MAX_CYCLES_PER_COMMIT` limit of 2 and pauses when the user is active (`is_user_busy`).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless—it receives a repo path or URL, parses it, and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

| Service | Playbook | Role |
|---------|----------|------|
| Raphael Mapper | `~/homelab-iac/deploy_mapper.yml` | Installs venv, copies code, enables unit |
| OtterWiki | Managed via `homelab-iac` | Provisions service, configures Git repo |

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — Runs the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — Runs the FastAPI app on port `8003` under the `raphael` system user.

Both are `enabled` at boot.

### Network & Ports

OtterWiki is reachable at `http://wiki.home:8080` (typically fronted by a reverse proxy mapping `wiki.home` to port 80/443). The mapper is accessed internally at `http://orin-nano:8003` by Raphael's tooling—no external exposure needed.

### SSH Publishing Flow

`wiki_write` uses `run_wiki_ssh` with a 15-second timeout. The remote command sequence is:

1. `mkdir -p` for the page's directory
2. Decode base64 content and write to `WIKI_REPO/<page>`
3. `git add` + `git commit` (skipped if no diff)

This ensures every wiki edit is version-controlled without requiring a push to a remote forge.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **FastAPI** | A modern Python web framework for building APIs, used here for the mapper's HTTP interface |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents to ground LLM responses |
| **LLM** | Large Language Model — the AI model that synthesizes wiki page content |
| **SHA** | Secure Hash Algorithm — a Git commit identifier (short hex string) |
| **systemd** | Linux init system that manages services (start/stop/enable) |
| **Ansible** | Declarative automation tool used to deploy and configure services |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores Markdown pages |
| **`PROJECT.yaml`** | A manifest file in a project repo declaring wiki pages, source files, and metadata for curation |
| **`SCAN_ROOTS`** | Directories the curation pipeline watches for `PROJECT.yaml` manifests |
| **base64** | A binary-to-text encoding scheme used to safely transfer file content over SSH |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:59 PM EST.*
