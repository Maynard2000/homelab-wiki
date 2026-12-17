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

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, plus any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, it resets the cycle counter.
- **Pending file queue:** Up to 50 changed files are queued in `~/.cache/raphael_wiki_state.json`. Each commit triggers at most 2 curation cycles (`MAX_CYCLES_PER_COMMIT`).
- **User-awareness:** The daemon pauses when the user is active (checked via `web.TASKS` and a 20-second idle window) to avoid competing for resources.
- **LLM selection:** `_wiki_planner.py` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints and picks whichever is available, falling back to `agx-orin`.
- **RAG enrichment:** Before synthesis, `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) for top-k context hits, grounding generated pages in existing knowledge.

### `wiki_write` — Publishing Mechanism

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints the Markdown body (minimum 10 characters).
3. Base64-encodes the content, SSHes into `orin-nano`, writes the file under `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install path | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing and is designed to extend to additional languages. It exposes its API on port `8003` and is entirely stateless—no database, no persistent storage.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

All services bind on `orin-nano` (`192.168.1.116`). OtterWiki is user-facing at `http://wiki.home`; the mapper and RAG are internal-only, consumed by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — state: `enabled`, confirmed `running`.
- **`raphael-mapper.service`** — state: `enabled`, confirmed `running`. Runs as the `raphael` system user from `/opt/raphael-mapper`.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.
- OtterWiki is similarly managed through `homelab-iac` Ansible roles (referenced in `profile_infra.yaml`).

### Curation Flow (End-to-End)

1. Developer pushes to `homelab-iac` or `lab-runner`.
2. `curate_wiki` daemon detects new HEAD SHA, queues changed files.
3. `_wiki_planner.py` reads source files (up to 4500 chars), queries RAG for context, and synthesizes a wiki page via LLM.
4. `wiki_write` publishes the page to `orin-nano` over SSH, commits to Git.
5. Page is live at `http://wiki.home/<slug>`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground output |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **SHA** | Secure Hash Algorithm — here, a Git commit identifier (hex string) |
| **systemd** | Linux init system and service manager; units define how daemons start/stop |
| **Ansible** | Automation tool for provisioning and configuration management |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (read/analyze via mapper), Surgeon (make targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **slug** | URL-friendly page identifier, e.g., `services/voice-stt-tts` maps to a `.md` file |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown pages |

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:10 AM EST.*
