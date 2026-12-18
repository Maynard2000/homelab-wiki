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

- **Commit detection:** Tracks `git_head` SHAs for `homelab-iac`, `lab-runner`, and any project under `SCAN_ROOTS` (`~/` and `~/projects/`) that contains a `PROJECT.yaml`. A fingerprint of all HEADs is compared each cycle; a mismatch resets the cycle counter.
- **Pending file queue:** Changed files from the last 15 commits are merged into a `pending_files` list (capped at 50). State persists in `~/.cache/raphael_wiki_state.json`.
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, falling back to `agx-orin` if neither responds.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) for contextual retrieval before synthesis.
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid competing with interactive sessions.
- **Cycle cap:** `MAX_CYCLES_PER_COMMIT = 2` prevents runaway regeneration.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing and is designed to extend to additional languages. It exposes a FastAPI HTTP interface consumed by Raphael's tool layer.

### Wiki Write Tool (`wiki_write.py`)

The `wiki_write` tool publishes pages to OtterWiki via SSH. Its workflow:

1. **Normalize & lint:** Accepts `page` and `content` args (with alias keys like `slug`, `path`, `body`, `markdown`). Runs `lint_wiki_path` (no spaces) and `lint_markdown` (minimum 10 chars).
2. **Base64 transfer:** Content is base64-encoded and piped over SSH to avoid quoting issues.
3. **Remote commit:** On the wiki host, the file is written under `WIKI_REPO`, staged with `git add`, and committed as `Raphael: update <page>` with author `raphael@homelab.local`.
4. **Confirmation:** Returns the public URL path (e.g., `http://wiki.home/services/voice-stt-tts`).

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

All services bind on `orin-nano` (`192.168.1.116`). The wiki is reachable at `http://wiki.home` via local DNS.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` for boot persistence. The mapper runs under the unprivileged `raphael` system user with a `nologin` shell, ensuring minimal attack surface.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — Provisions `/opt/raphael-mapper`, creates the `venv`, installs the systemd unit, and starts the service.
- **OtterWiki** — Deployed via its own Ansible role within `homelab-iac` (standard OtterWiki installation with Git backend).

### Curation Wiring

The `curate_wiki` daemon connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. It reads source repos locally (`IAC_DIR`, `RUNNER_DIR`), queries the RAG service for context, calls an LLM for synthesis, and writes results back to the wiki via `wiki_write` over SSH. The `_wiki_planner` module discovers project repos by scanning for `PROJECT.yaml` manifests, extracting page slugs, file lists, and RAG queries defined in each manifest.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source material |
| **SSH** | Secure Shell — encrypted remote-access protocol used for wiki writes and file transfers |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **FastAPI** | A modern Python web framework for building HTTP APIs, used by `raphael-mapper` |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable on boot) |
| **Ansible** | Declarative IT automation tool; playbooks describe desired server state |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (mapper queries for structure) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and schemas extracted from source |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults |
| **`PROJECT.yaml`** | A manifest file in a repo declaring its wiki pages, source files, and RAG

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:48 PM EST.*
