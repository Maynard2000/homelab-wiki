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

Both units are set to `enabled` (start on boot) and confirmed `running` in `profile_infra.yaml`.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Discovery** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git HEAD` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **LLM Selection** — `_pick_llm_url` probes health endpoints on `agx-orin` and `z170n` LLM servers, choosing whichever is reachable.
3. **RAG Enrichment** — `query_rag` sends queries to the RAG service (`raphael-rag` on port `8002`) to retrieve relevant context chunks before synthesis.
4. **Page Synthesis** — The planner generates or updates Markdown pages, then `wiki_write` publishes them.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary and `linkify_markdown` inserts cross-reference anchors automatically.

State persists in `~/.cache/raphael_wiki_state.json`, tracking pending files, last-curated timestamps, and a commit fingerprint to avoid redundant cycles (max 2 cycles per commit).

### `wiki_write` — Publishing Mechanism

The `wiki_write` tool accepts a `page` path and `content` body. It:

- Validates the path via `lint_wiki_path` (no spaces allowed) and lints Markdown for minimum length.
- Base64-encodes the content and SSHes into `orin-nano` as the configured `SSH_USER`.
- Creates directories, writes the file into `WIKI_REPO`, stages it with `git add`, and commits as `Raphael <raphael@homelab.local>`.
- Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Deployment Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (`nologin`) |
| Ansible playbook | `deploy_mapper.yml` |

The mapper supports a Python parser (`parsers/py_parser.py` via stdlib `ast`) that extracts classes, functions, imports, and call graphs. It is entirely stateless—each request parses the target repo fresh and returns structured JSON.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |
| Raphael RAG | `8002` | HTTP |
| Raphael Router | `8085` | HTTP |

All services bind on `orin-nano` (`192.168.1.116`). The wiki is reachable at `http://wiki.home` via DNS/reverse-proxy on port `8080`.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — Manages the OtterWiki process. State: `enabled` + `running`.
- **`raphael-mapper.service`** — Manages the FastAPI app under the `raphael` system user. State: `enabled` + `running`.

### Ansible Playbooks

Deployment is automated from `homelab-iac`:

- **`deploy_mapper.yml`** — Provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs dependencies, and enables the systemd unit.
- OtterWiki deployment follows the same Ansible-driven pattern from `homelab-iac`.

### SSH & Security

Raphael connects to `orin-nano` using a dedicated SSH key (`SSH_KEY_PATH`) with `BatchMode=yes` and a 5-second connect timeout. The `raphael` system account on the mapper side uses `nologin` shell—no interactive access is permitted.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context chunks before LLM synthesis |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **systemd** | Linux init system that manages services (start, stop, enable on boot) |
| **Ansible** | Automation tool that provisions and configures servers via YAML playbooks |
| **FastAPI** | A modern Python web framework for building APIs |
| **Scout & Surgeon** | Raphael's code-editing pattern: scout (mapper) inspects code cheaply, surgeon (LLM) makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores Markdown pages |
| **`PROJECT.yaml`** | A manifest file that tells `curate_wiki` which repos to scan and what pages to generate |
| **Commit fingerprint** | A hash of all repo HEADs used to detect when new commits warrant re-curation |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:03 PM EST.*
