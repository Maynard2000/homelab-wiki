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

The `curate_wiki` tool orchestrates automated wiki maintenance:

- **Commit detection:** `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any project discovered via `PROJECT.yaml` manifests under `SCAN_ROOTS` (`~/` and `~/projects`). Changed files are queued (up to 50 pending).
- **LLM selection:** `_pick_llm_url` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) health endpoints, choosing whichever is reachable.
- **RAG enrichment:** `query_rag` hits the RAG service (`raphael-rag`, port `8002`) for contextual hits before synthesis.
- **Publishing:** `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **State:** Persisted at `~/.cache/raphael_wiki_state.json`; supports pause/resume, pruning, and a glossary rebuild cycle.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper exposes its API on port `8003`. It supports Python AST parsing (extracting classes, functions, imports, and call graphs) and is designed to be called by Raphael's Scout phase before any code edit is attempted.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on `orin-nano`'s LAN address `192.168.1.116`. OtterWiki is fronted by the `wiki.home` DNS/hosts entry for human access.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start automatically on boot. The mapper runs under the unprivileged `raphael` system account.

### Ansible Playbooks

Deployment is managed from the `homelab-iac` repository:

- **Mapper:** `deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the venv, installs the systemd unit, and starts the service.
- **OtterWiki:** Deployed via its own playbook (referenced in `profile_infra.yaml`); the wiki repo is initialized and served on port `8080`.

### Wiki Write Flow (SSH)

The `wiki_write` tool performs these steps over SSH:

1. Lint the page path and Markdown content (minimum 10 chars).
2. Base64-encode the body.
3. SSH into `orin-nano` as the configured `SSH_USER` using `SSH_KEY_PATH`.
4. `mkdir -p` the target directory, decode and write the file.
5. `git add` and `git commit` (skipped if no diff).
6. Return the published URL: `http://wiki.home/<slug>`.

### Curation Cycle

The `curate_wiki` tool runs in a background thread, respecting a user-busy check (`is_user_busy`—pauses if Raphael has active tasks or the user interacted within the last 20 seconds). It caps at `MAX_CYCLES_PER_COMMIT = 2` per detected commit fingerprint to avoid runaway loops.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis without executing it. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM responses. |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source files. |
| **FastAPI** | A modern Python web framework for building APIs; used by `raphael-mapper`. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages. |
| **systemd** | Linux init system that manages services (start/stop/enable on boot). |
| **Ansible** | Declarative automation tool used to deploy and configure servers from YAML playbooks. |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write files and run commands on `orin-nano`. |
| **HEAD** | Git pointer to the latest commit on the current branch. |
| **slug** | URL-friendly page identifier (e.g., `services/otterwiki.md`). |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (inspect via mapper) then Surgeon (make targeted edits). |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads in a codebase. |
| **Config Key Map** | A structured summary of configuration keys and their locations across a project. |
| **`PROJECT.yaml`** | A manifest file in a repo that declares wiki pages, source files, and metadata for automated curation. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:05 PM EST.*
