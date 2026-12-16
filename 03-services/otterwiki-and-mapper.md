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

The `curate_wiki` tool runs as a background daemon inside `lab-runner`. Its workflow:

1. **Commit detection** — `_refresh_pending_commits` compares `git_head` SHAs for `homelab-iac`, `lab-runner`, and every discovered project repo (any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`). Changed files are queued in `pending_files` (capped at 50).
2. **LLM synthesis** — `_wiki_planner.py` selects a healthy LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL` via `/health` probe), reads source files (up to 4 500 chars each, redacted), queries the RAG service (`raphael-rag` on port `8002`) for context, and generates structured Markdown.
3. **Publishing** — `wiki_write` base64-encodes the page, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **State tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` persists pending files, last-curated timestamps, repo SHAs, and a commit fingerprint. A `cycles_this_commit` counter caps processing at `MAX_CYCLES_PER_COMMIT = 2` per commit to avoid runaway loops.
5. **User-awareness** — `is_user_busy()` checks active web tasks and a 20-second idle window; the daemon yields when the user is interacting with Raphael.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless—each request parses the target repo on the fly and returns a structured summary. No database or persistent cache is required.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs `raphael-mapper` to `/opt/raphael-mapper`, creates venv, configures systemd unit |
| `homelab-iac` (general) | `orin-nano` | Provisions OtterWiki, enables both services |

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — runs the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — runs the FastAPI app on port `8003` under the `raphael` system user.

Both are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot.

### Port Map (orin-nano)

| Port | Service |
|------|---------|
| `8001` | `raphael-stt` |
| `8002` | `raphael-rag` |
| `8003` | `raphael-mapper` |
| `8080` | `otterwiki` |
| `8085` | `raphael-router` |
| `8880` | `raphael-tts` |

### SSH & Wiki Write Path

`wiki_write` connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. The remote command creates directories, decodes the base64 payload, writes the Markdown file, and runs `git add` + `git commit` inside `WIKI_REPO`. A 15-second timeout guards each write.

### Project Discovery

`_wiki_planner.py` scans `SCAN_ROOTS` (home directory and `~/projects`) for `*/PROJECT.yaml` manifests. Each manifest can declare `pages` with `slug`, `title`, `files`, and `rag_query` fields, enabling automated wiki page generation for any project in the lab. Archived projects (`status: archived`) are skipped.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and injects them into an LLM prompt to ground responses in real data. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic OpenAPI docs. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how daemons start, stop, and restart. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and deploy software across servers over SSH. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote command execution and file transfer. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `git rev-parse HEAD`) used to detect new changes since the last scan. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: the "Scout" phase uses `raphael-mapper` to gather structured code summaries cheaply; the "Surgeon" phase applies targeted edits based on those summaries. |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads extracted

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:52 PM EST.*
