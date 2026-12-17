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

### Raphael Mapper Details

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-mapper` |
| Python environment | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports a **Python parser** (`parsers/py_parser.py` via stdlib `ast`) that extracts imports, classes, functions, and call graphs from `.py` files. It also provides Web Contract Map and Config Key Map parsers for broader project introspection.

### OtterWiki Curation Pipeline

The `curate_wiki` tool operates as a background daemon with these key components:

- **State file:** `~/.cache/raphael_wiki_state.json` — tracks pending files, last curated commits, and cursor position.
- **Repo scanning:** Monitors `homelab-iac` (`IAC_DIR`), `lab-runner` (`RUNNER_DIR`), and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml` manifest.
- **Commit fingerprinting:** Computes a SHA1 fingerprint of all repo HEADs; when it changes, resets the cycle counter (max 2 cycles per commit).
- **User-awareness:** `is_user_busy()` checks active web tasks and recent activity (20-second window) to avoid competing for resources.
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, preferring whichever is responsive.
- **RAG integration:** `query_rag()` hits the RAG service at `RAG_URL` for contextual retrieval before synthesis.

### Wiki Write Mechanism

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content and transfers it via `run_wiki_ssh`.
4. Commits to the Git repo as user `Raphael <raphael@homelab.local>`.
5. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on `orin-nano`'s LAN IP (`192.168.1.116`). OtterWiki is fronted by `http://wiki.home` via DNS/reverse-proxy configuration.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user.

Both are `enabled` at boot and confirmed `running` in infrastructure profiles.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the isolated venv, installs the `raphael` system user, and configures the systemd unit.
- OtterWiki deployment follows the same Ansible-driven pattern from `homelab-iac`.

### Curation Workflow (End-to-End)

1. Developer pushes a commit to `homelab-iac` or `lab-runner`.
2. `curate_wiki` daemon detects the new HEAD via `git_changed_files()`.
3. Changed files are queued in `pending_files` (capped at 50).
4. For each file, the planner reads source (max 4500 chars), queries RAG for context, and synthesizes a wiki page via LLM.
5. The page is published via `wiki_write` over SSH to `orin-nano`.
6. A glossary rebuild and cross-link pass (`_wiki_glossary`) runs afterward.
7. The home page is updated with timestamps and subject links.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable) |
| **Ansible** | Infrastructure-as-code tool for automating server provisioning |
| **Scout & Surgeon** | Raphael's code-editing pattern: Scout (mapper) gathers structure, Surgeon (LLM) makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their signatures |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores Markdown pages |
| **PROJECT.yaml** | A manifest file in a repo declaring wiki page slugs, source files, and metadata for curation |
| **commit fingerprint** | A SHA1 hash of all monitored repo HEADs, used to detect when new work needs curation |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:23 PM EST.*
