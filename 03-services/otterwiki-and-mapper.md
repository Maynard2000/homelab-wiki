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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Stores SHA fingerprints per repo (`homelab-iac`, `lab-runner`, and any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). On each cycle it diffs `HEAD` against the last known SHA to find changed files.
- **Pending queue:** Changed files are merged into a `pending_files` list (capped at 50). A `commit_fingerprint` hash resets the cycle counter (`MAX_CYCLES_PER_COMMIT = 2`) whenever new commits land.
- **User-awareness:** `is_user_busy()` checks whether Raphael has active web tasks or was recently interacted with (20-second cooldown), pausing curation during live sessions.
- **State persistence:** All state lives in `~/.cache/raphael_wiki_state.json`—tracks paused/resumed status, last curated timestamps, and repo SHAs.
- **Remote page listing:** SSHes into `WIKI_HOST` as `SSH_USER` with `SSH_KEY_PATH`, runs `find` on `WIKI_REPO` to enumerate existing `.md` pages.
- **LLM selection:** `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), picking whichever responds first.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) for contextual retrieval before synthesis.

### wiki_write — Publishing Mechanism

The `wiki_write` tool handles page creation/updates:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content, SSHes into the wiki host, writes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Deployment Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (nologin) |
| Playbook | `deploy_mapper.yml` |

The mapper supports Python parsing via `parsers/py_parser.py` (stdlib `ast` module) and additional parsers for web contracts and config keys.

## Deployment & Wiring

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, installs the venv, and enables `raphael-mapper.service`.
- **OtterWiki:** Deployed via its own playbook in `homelab-iac`; the `otterwiki.service` unit manages the process on port `8080`.

### Port Map (orin-nano)

| Service | Port | State |
|---------|------|-------|
| OtterWiki | `8080` | running |
| Raphael Mapper | `8003` | running |
| Raphael RAG | `8002` | running |
| Raphael Router | `8085` | running |

### SSH & Git Integration

The curation pipeline connects to `orin-nano` via SSH key (`SSH_KEY_PATH`) as `SSH_USER`. All wiki writes are atomic: file creation, git staging, and commit happen in a single remote command with a 15-second timeout. The `WIKI_REPO` path is the root of the Git-backed Markdown tree served by OtterWiki.

### Project Discovery

`_discover_project_repos()` scans `SCAN_ROOTS` (home directory and `~/projects`) for `PROJECT.yaml` manifests. Each manifest declares pages with slugs, titles, RAG queries, and source files. Archived projects (`status: archived`) are skipped. This allows any new project to automatically get wiki coverage without manual registration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground answers |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SHA** | Secure Hash Algorithm — Git commit identifier (hex string) |
| **venv** | Python virtual environment — isolated dependency directory |
| **systemd** | Linux init system that manages service lifecycle (start/stop/enable) |
| **Ansible** | Declarative automation tool for server provisioning and config management |
| **FastAPI** | Lightweight Python web framework used to build the mapper's REST API |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze) then Surgeon (surgical edits) |
| **Web Contract Map** | Structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | Extracted inventory of configuration keys and their values across files |
| **WIKI_REPO** | The Git repository path on orin-nano where OtterWiki stores Markdown pages |
| **SCAN_ROOTS** | Directories searched for `PROJECT.yaml` manifests to auto-discover projects |
| **commit_fingerprint** | Hash of all repo HEADs combined; used to detect when new commits warrant re-curation |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:07 AM EST.*
