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

The `curate_wiki` tool orchestrates a multi-step documentation loop:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git HEAD` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` (`~/` and `~/projects/`), reads each `PROJECT.yaml`, skips archived projects, and extracts page slugs, titles, RAG queries, and source file lists.
3. **LLM Synthesis** — `_wiki_planner` picks a healthy LLM endpoint (tries `ORIN_LLM_URL` first, falls back to `Z170N_LLM_URL`), reads source files (redacted, max 4500 chars), queries the RAG service for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across all pages.

State is persisted to `~/.cache/raphael_wiki_state.json`. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user tasks.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |

The mapper exposes a FastAPI app. It supports Python AST parsing and is designed to extend to additional parsers. The service is stateless—each request parses the requested file or repo segment and returns structured data.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs `/opt/raphael-mapper`, creates venv, configures systemd unit |
| (OtterWiki playbook) | `orin-nano` | Provisions OtterWiki, initializes `WIKI_REPO` |

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) set to `enabled` state. The mapper runs under the unprivileged `raphael` system account.

### Network & Ports

- **OtterWiki**: `8080` — accessible at `http://wiki.home` (DNS/routing handled elsewhere in the homelab).
- **Raphael Mapper**: `8003` — internal API, consumed by Raphael's tool chain.

### SSH Publishing Path

`wiki_write` uses `run_wiki_ssh` with a dedicated SSH key (`SSH_KEY_PATH`) and user (`SSH_USER`) to reach `WIKI_HOST`. The remote command creates directories, decodes base64 content, and commits atomically. Timeout is 15 seconds.

### Curation Triggers

`curate_wiki` runs as a daemon (`_DAEMON_STARTED` flag). It respects a `MAX_CYCLES_PER_COMMIT` limit of 2 to avoid runaway loops. The `is_user_busy` function checks both active web tasks and a 20-second idle window before allowing curation work.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM output |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **systemd** | Linux init system that manages services (start/stop/enable on boot) |
| **Ansible** | Declarative automation tool used to provision and configure servers |
| **FastAPI** | A modern Python web framework for building APIs |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze) then Surgeon (targeted edits) |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages |
| **PROJECT.yaml** | A manifest file in a project directory declaring its wiki pages, source files, and metadata |
| **SCAN_ROOTS** | Directories (`~/`, `~/projects/`) that `curate_wiki` scans for `PROJECT.yaml` files |
| **base64** | Encoding scheme that converts binary/text data to ASCII-safe strings for safe SSH transfer |
| **HEAD** | Git pointer to the latest commit on the current branch |
| **SHA** | Secure Hash Algorithm — here referring to a Git commit hash used to detect new changes |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:03 AM EST.*
