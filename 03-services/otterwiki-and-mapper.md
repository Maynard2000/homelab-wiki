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

The `curate_wiki` tool is the brain behind OtterWiki's content lifecycle. It operates as a background daemon with the following key behaviors:

- **Commit scanning:** `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac` (`IAC_DIR`), `lab-runner` (`RUNNER_DIR`), and any project under `SCAN_ROOTS` (`~/`, `~/projects`) that contains a `PROJECT.yaml`. Changed files are queued in a `pending_files` list (capped at 50).
- **Cycle limiting:** A maximum of 2 curation cycles per commit fingerprint prevents runaway loops.
- **User-awareness:** `is_user_busy()` pauses curation when Raphael has active web tasks or recent user interaction (within 20 seconds), avoiding resource contention.
- **State persistence:** All state is stored in `~/.cache/raphael_wiki_state.json`, tracking paused status, pending files, last-curated timestamps, and repo SHAs.
- **LLM selection:** `_pick_llm_url` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) health endpoints, choosing whichever is reachable.
- **RAG enrichment:** `query_rag` sends queries to the RAG service (`raphael-rag` on port `8002`) to retrieve relevant context for page synthesis.

### `wiki_write` — Publishing Mechanism

The `wiki_write` tool handles page creation and updates:

1. **Input validation:** `lint_wiki_path` ensures a valid relative path; `lint_markdown` enforces a minimum of 10 characters.
2. **SSH transport:** Content is base64-encoded, sent via `run_wiki_ssh` to `orin-nano`, decoded into `WIKI_REPO`, then committed with author `Raphael <raphael@homelab.local>`.
3. **Idempotent commits:** `git diff --cached --quiet` skips the commit if content is unchanged.
4. **Return value:** Confirms publication with the URL path (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing and is designed to be stateless—each request parses the target repository fresh, returning structured data without persistent storage.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (resolved via local DNS). The mapper is accessed internally by Raphael's tooling on port `8003`.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper`, running as the `raphael` system user.

Both are `enabled` at boot and confirmed `running` in infrastructure profiling.

### Ansible Playbooks

Deployment is automated from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.
- OtterWiki deployment follows the same Ansible-driven pattern from `homelab-iac`.

### Curation Wiring

The `curate_wiki` daemon connects to:

- **RAG service** (`raphael-rag`, port `8002`) for context retrieval via `/search`.
- **LLM endpoints** on `orin-nano` or `z170n` for page synthesis.
- **`orin-nano`** via SSH (key-based auth using `SSH_KEY_PATH`) for remote page listing and `wiki_write` publishing.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **FastAPI** | A modern Python web framework for building APIs |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable) |
| **Ansible** | Automation tool for provisioning and configuration management |
| **Scout & Surgeon** | Raphael's code-editing pipeline: Scout (mapper) inspects code cheaply, Surgeon makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, methods, and schemas extracted by the mapper |
| **Config Key Map** | A structured summary of configuration keys and their values extracted by the mapper |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`SCAN_ROOTS`** | Directory paths (`~/`, `~/projects`) that `curate_w

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:46 AM EST.*
