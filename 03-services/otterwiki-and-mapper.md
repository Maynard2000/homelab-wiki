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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with these key behaviors:

- **Commit scanning:** Tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. Changed files are queued in `pending_files` (capped at 50).
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) via `/health` endpoints, choosing whichever is responsive.
- **RAG enrichment:** `query_rag()` hits the RAG service at `RAG_URL` (`/search`) to pull contextual hits before synthesis.
- **State persistence:** All curation state lives in `~/.cache/raphael_wiki_state.json`, tracking paused status, pending files, last-curated timestamps, and commit fingerprints.
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid competing with interactive sessions.
- **Cycle limit:** `MAX_CYCLES_PER_COMMIT = 2` prevents runaway regeneration on a single commit.

### wiki_write — Publishing Mechanism

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content and pipes it through `run_wiki_ssh` to the remote `WIKI_REPO`.
4. Commits with author `Raphael <raphael@homelab.local>`.
5. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Deployment Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (nologin) |
| Playbook | `deploy_mapper.yml` |
| Parser | `parsers/py_parser.py` (stdlib `ast`) |

The mapper supports Python parsing via the standard library `ast` module, extracting classes, functions, imports, and call relationships. It also produces Web Contract Maps and Config Key Maps for non-Python artifacts.

## Deployment & Wiring

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, installs the venv, and enables `raphael-mapper.service`.
- **OtterWiki:** Deployed via its own Ansible role within `homelab-iac`; the `otterwiki.service` unit is enabled and running on port `8080`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both are accessible on the `192.168.1.0/24` LAN. The wiki is reachable at `http://wiki.home` (resolved via local DNS/reverse proxy). The mapper is queried directly by Raphael's tool layer at `http://192.168.1.116:8003`.

### Systemd Units

Both services use systemd with `enabled` state, ensuring they start on boot. The `profile_infra.yaml` inventory confirms both are detected as `running` during infrastructure profiling.

### SSH Wiring for Wiki Writes

The `wiki_write` and `curate_wiki` tools connect to `orin-nano` using:
- `SSH_KEY_PATH` — dedicated SSH key
- `SSH_USER` — configured user account
- `WIKI_HOST` — target hostname/IP
- `BatchMode=yes` and `ConnectTimeout=5` for non-interactive, fast-fail connections

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground responses |
| **LLM** | Large Language Model — AI model used for text synthesis (e.g., GPT, Llama) |
| **venv** | Python virtual environment — isolated directory for Python packages |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **systemd** | Linux init system that manages services (start/stop/enable) |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (analyze via mapper) then Surgeon (make targeted edits) |
| **Web Contract Map** | Structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | Extracted inventory of configuration keys and their values across files |
| **HEAD** | Git pointer to the latest commit on the current branch |
| **SHA** | Secure Hash Algorithm — unique identifier for a Git commit (e.g., `a1b2c3d`) |
| **slug** | URL-friendly page identifier (e.g., `services/voice-stt-tts.md`) |
| **PROJECT.yaml** | Manifest file declaring a project's wiki pages, source files, and metadata |
| **FastAPI** | Lightweight Python web framework used to build the mapper's REST API |
| **base64** | Encoding scheme converting binary/text to ASCII-safe strings for safe transport |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:21 AM EST.*
