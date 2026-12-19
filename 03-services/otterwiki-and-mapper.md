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

The `curate_wiki` tool orchestrates a multi-stage pipeline:

1. **Commit Detection** — `_refresh_pending_commits()` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files.
2. **Project Discovery** — `_discover_project_repos()` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, extracting page slugs, titles, RAG queries, and source file lists. Archived projects are skipped.
3. **LLM Synthesis** — `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), selecting whichever is reachable. Source files are read via `read_safe()` (capped at 4,500 chars, redacted), and RAG context is pulled from the `RAG_URL` search endpoint.
4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `WIKI_HOST`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and a commit fingerprint. A `MAX_CYCLES_PER_COMMIT` cap of 2 prevents runaway loops.

The pipeline respects user activity: `is_user_busy()` checks for active web tasks and a 20-second idle window before allowing curation cycles.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless—it receives a repo path or file content, returns structured JSON summaries. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, installs the Python venv, and registers `raphael-mapper.service`.
- **OtterWiki:** Deployed via its own Ansible role in `homelab-iac`; the `otterwiki.service` unit manages the process on port `8080`.

### Systemd Units

Both services use standard systemd units with `enabled` state:

```
otterwiki.service      → port 8080
raphael-mapper.service → port 8003
```

### Network & Ports

| Service | Port | Protocol | Access |
|---------|------|----------|--------|
| OtterWiki | `8080` | HTTP | `http://wiki.home` |
| Raphael Mapper | `8003` | HTTP | Internal API |

OtterWiki is user-facing via the `wiki.home` hostname. The mapper is internal-only, consumed by Raphael's tool chain during code analysis sessions.

### SSH Publishing Path

`wiki_write` connects to `WIKI_HOST` using `SSH_KEY_PATH` and `SSH_USER` (configured in `config.py`). The remote command creates directories, decodes base64 content, stages the file, and commits—only if `git diff --cached` shows changes. This idempotent approach avoids empty commits.

### RAG Integration

The curation pipeline queries the RAG service (`RAG_URL`, port `8002`) for contextual hits relevant to each changed file, enriching synthesized pages with cross-references to existing documentation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **FastAPI** | A modern Python web framework for building APIs with automatic docs and async support |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents to ground LLM responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **SHA** | Secure Hash Algorithm — a git commit identifier (short hex string) |
| **SSH** | Secure Shell — encrypted remote terminal protocol used for publishing |
| **systemd** | Linux init system that manages services (start/stop/enable) |
| **Ansible** | Infrastructure-as-code tool for automating server provisioning |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (mapper queries) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and schemas in a codebase |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores Markdown pages |
| **`SCAN_ROOTS`** | Directories (`~/`, `~/projects`) that `curate_wiki` watches for `PROJECT.yaml` manifests |
| **Commit Fingerprint** | A SHA-1 hash of all repo HEADs, used to detect when new commits arrive |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:54 PM EST.*
