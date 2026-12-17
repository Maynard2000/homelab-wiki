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

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, plus any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, it resets the cycle counter.
- **Pending file queue:** Up to 50 changed files are queued in `~/.cache/raphael_wiki_state.json`. Each commit triggers at most 2 curation cycles (`MAX_CYCLES_PER_COMMIT`).
- **User-awareness:** The daemon checks `is_user_busy()`—if Raphael has active web tasks or was recently active (within 20 seconds), curation pauses to avoid contention.
- **LLM selection:** `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), picking whichever responds first.
- **RAG enrichment:** `query_rag()` sends queries to the RAG service (`raphael-rag` on port `8002`) to pull relevant context before synthesizing pages.

### `wiki_write` — Publishing Mechanism

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content and sends it via `run_wiki_ssh`.
4. On the remote host: creates directories, decodes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
5. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Deploy playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python [AST](/glossary#ast) parsing and is designed to produce Web Contract Maps and Config Key Maps for non-Python artifacts.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (reverse-proxied or DNS-resolved). The mapper is consumed internally by Raphael's tool chain—no external exposure needed.

### Systemd & Ansible

Both services are managed by systemd units (`otterwiki.service`, `raphael-mapper.service`) set to `enabled`. Deployment is handled through Ansible playbooks in `homelab-iac`:

- **Mapper:** `deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.
- **OtterWiki:** Managed via its own playbook (implied by `profile_infra.yaml` state tracking).

### Curation Flow (End-to-End)

1. Developer pushes to `homelab-iac` or `lab-runner`.
2. `curate_wiki` daemon detects new HEAD SHA, queues changed files.
3. For each file: reads source (max 4500 chars, redacted), queries RAG for context, synthesizes a wiki page via LLM.
4. `wiki_write` publishes the page over SSH to `orin-nano`, commits to `WIKI_REPO`.
5. OtterWiki serves the updated page at `http://wiki.home`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground outputs |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source code |
| **SSH** | Secure Shell — encrypted remote-access protocol used to publish wiki pages |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **HEAD** | The latest commit on a Git branch |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit (short hex string) |
| **FastAPI** | A modern Python web framework used to build the mapper's HTTP API |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable on boot) |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (mapper queries for structure) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`SCAN_ROOTS`** | Directories (`~/`, `~/projects`) scanned for `PROJECT.yaml` manifests to auto-discover repos |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:48 AM EST.*
