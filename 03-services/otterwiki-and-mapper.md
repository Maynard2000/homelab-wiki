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

The `curate_wiki` tool is the brain behind OtterWiki. It operates as a background daemon with these key behaviors:

- **Commit scanning:** `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` (`~/`, `~/projects/`) that contains a `PROJECT.yaml`. Changed files are queued (up to 50 pending).
- **LLM selection:** `_pick_llm_url` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) via `/health` endpoints, choosing whichever is reachable.
- **RAG enrichment:** `query_rag` hits the RAG service at `RAG_URL/search` to pull relevant context for page synthesis.
- **State persistence:** All progress is saved to `~/.cache/raphael_wiki_state.json`, including paused state, pending files, last-curated timestamps, and commit fingerprints.
- **User-aware scheduling:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid competing with interactive sessions.
- **Cycle limit:** `MAX_CYCLES_PER_COMMIT = 2` prevents runaway regeneration.

### `wiki_write` — Publishing Mechanism

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content and sends it via `run_wiki_ssh` to `orin-nano`.
4. On the remote host: creates directories, writes the file, stages it, and commits as `Raphael: update <page>`.

### `raphael-mapper` — Deployment Details

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-mapper` |
| Python environment | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |
| Supported parsers | Python (`parsers/py_parser.py` via stdlib `ast`) |

The mapper is entirely stateless—it receives a repo path or file content, parses it, and returns structured JSON. No database, no cache.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are bound to `orin-nano` and accessible on the `192.168.1.x` LAN. OtterWiki is fronted by `wiki.home` (DNS/reverse-proxy resolves to this host).

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app on port `8003`, running as the `raphael` system user.

Both are `enabled` at boot and confirmed `running` in the infrastructure profile.

### Ansible Playbooks

Deployment is fully automated from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs dependencies, and configures the systemd unit.
- OtterWiki is similarly managed through the `homelab-iac` inventory and playbooks.

### SSH & Git Integration

The curation pipeline connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` (configured in `config.py`). The `WIKI_REPO` path on the remote host is the Git working tree that OtterWiki serves. Commits are authored as `Raphael <raphael@homelab.local>`.

### Project Discovery via `PROJECT.yaml`

Any repository under `SCAN_ROOTS` containing a `PROJECT.yaml` is auto-discovered. The manifest supports:

- `status: active|archived` — archived repos are skipped.
- `domain` — default namespace (e.g., `04-projects`).
- `pages[]` — array of page definitions with `slug`, `title`, `files`, and `rag_query` fields.

This means adding a new project to the homelab only requires dropping a `PROJECT.yaml`—the curation daemon picks it up on the next cycle.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents to enrich LLM prompts |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote-access protocol used for publishing wiki pages |
| **systemd** | Linux init system that manages services (start/stop/enable) |
| **Ansible** | Automation tool for configuring and deploying servers via YAML playbooks |
| **Scout & Surgeon** | Raphael's code-editing pattern: Scout (mapper) inspects code cheaply, Surgeon makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, methods, and schemas extracted by the mapper |
| **Config Key Map** | A structured summary of configuration keys and their values extracted by the mapper |
| **`PROJECT.yaml`** | A manifest file in a repo that

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:02 AM EST.*
