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

- **Commit detection:** Tracks `git_head` SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. A fingerprint of all HEADs resets the cycle counter on new commits.
- **Pending file queue:** Changed files are merged into a `pending_files` list (capped at 50). State persists in `~/.cache/raphael_wiki_state.json`.
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) via `/health` endpoints, choosing whichever is reachable.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) to pull relevant context before synthesis.
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid competing for resources.
- **Cycle limit:** `MAX_CYCLES_PER_COMMIT = 2` prevents runaway regeneration.

### wiki_write — Publishing Mechanism

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the body, then runs a remote command that creates directories, writes the file, and commits with author `Raphael <raphael@homelab.local>`.
4. Returns the public URL: `http://wiki.home/<path>` (minus `.md` suffix).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing and is designed to extend to additional languages. It exposes its API on port `8003` and is entirely stateless—no database, no persistent storage.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is fronted by a reverse proxy at `wiki.home`. The mapper is internal-only, consumed by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the wiki process, enabled on boot.
- **`raphael-mapper.service`** — manages the FastAPI app under the `raphael` system user, enabled on boot.

### Ansible Playbooks

Deployment is fully automated from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs the FastAPI app, and enables the systemd unit.
- OtterWiki deployment is managed through the same `homelab-iac` repository structure.

### SSH Wiring for wiki_write

The `wiki_write` tool connects via SSH using `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` from `config.py`. The remote command sequence is:

```
mkdir -p $WIKI_REPO/<dir> → base64 decode → write file → git add → git commit
```

This ensures every wiki edit is version-controlled without requiring a full Git client on the Raphael side.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **FastAPI** | A modern Python web framework for building APIs, used by raphael-mapper |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **systemd** | Linux init system that manages services (start/stop/enable on boot) |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **SHA** | Secure Hash Algorithm — Git commit identifier (e.g., `a1b2c3d`) |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (analyze via mapper) then Surgeon (make targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and schemas extracted by the mapper |
| **Config Key Map** | A structured summary of configuration keys and their values extracted by the mapper |
| **PROJECT.yaml** | A manifest file in a repo that declares wiki pages, source files, and metadata for curation |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **Base64** | A binary-to-text encoding scheme used to safely transfer file content over SSH |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:06 AM EST.*
