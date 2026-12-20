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

The `curate_wiki` tool orchestrates automated wiki maintenance:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL` via health check), reads source files (up to 4,500 chars each), queries RAG for context, and generates Markdown.
3. **Publishing** — `wiki_write` base64-encodes the content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **State Tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last curated timestamps, repo SHAs, and pause/resume status. A fingerprint of all repo HEADs resets the cycle counter on new commits.
5. **User-Aware Throttling** — `is_user_busy()` checks active web tasks and recent user activity (20-second window) to avoid clobbering during interactive sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper supports Python AST extraction natively. It is designed to be stateless—each request parses the target repo on demand and returns structured output.

## Deployment & Wiring

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, installs the Python venv, and enables `raphael-mapper.service`.
- **OtterWiki:** Deployed via its own Ansible role in `homelab-iac`; the `otterwiki.service` unit is enabled and running on port `8080`.

### Systemd Units

Both services use standard systemd units:

- `otterwiki.service` — starts on boot, listens on `8080`.
- `raphael-mapper.service` — starts on boot, listens on `8003`, runs as user `raphael`.

### Port Map (orin-nano)

| Service | Port | State |
|---------|------|-------|
| OtterWiki | `8080` | running |
| Raphael Mapper | `8003` | running |
| Raphael RAG | `8002` | running |
| Raphael Router | `8085` | running |

### Wiki Write Flow

The `wiki_write` tool accepts `page` (relative path) and `content` (Markdown). It validates the path via `lint_wiki_path`, lints the Markdown for minimum length, base64-encodes the body, and executes a remote SSH command that creates directories, writes the file, and commits to Git. The tool returns a confirmation with the published URL.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context from a vector store before LLM generation |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote command execution protocol |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit |
| **FastAPI** | A modern Python web framework used to build the mapper's REST API |
| **Systemd** | The init system and service manager on Linux; manages unit lifecycle |
| **Ansible** | An automation tool for provisioning and configuration management |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (analyze via mapper) then Surgeon (apply targeted edits) |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads in a codebase |
| **Config Key Map** | A structured summary of configuration keys and their locations across files |
| **PROJECT.yaml** | A manifest file in a repo that declares wiki page slugs, source files, and RAG queries for automated curation |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:40 AM EST.*
