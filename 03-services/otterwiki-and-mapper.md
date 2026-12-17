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

The `curate_wiki` tool orchestrates automated wiki maintenance:

- **Commit detection:** `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It records each repo's HEAD SHA and diffs against the last known SHA to find changed files.
- **State persistence:** A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, and a commit fingerprint.
- **User-awareness:** `is_user_busy()` pauses curation when active tasks are running or the user has been active within the last 20 seconds.
- **Publishing:** The `wiki_write` tool base64-encodes Markdown content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **LLM selection:** `_pick_llm_url` probes health endpoints on `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), choosing whichever is reachable.
- **RAG enrichment:** `query_rag` sends queries to the RAG service (`raphael-rag`, port `8002`) to pull relevant context for page synthesis.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing and is designed to extend to additional languages. It exposes its API on port `8003` and is entirely stateless—each request parses the target repository fresh.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (resolved via local DNS). The mapper is accessed internally by Raphael's tooling on port `8003`.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start automatically on boot. The mapper runs under the unprivileged `raphael` system account.

### Ansible & Playbooks

Deployment is managed through `homelab-iac`:

- **`deploy_mapper.yml`** — installs `raphael-mapper` to `/opt/raphael-mapper`, creates the isolated Python venv, configures the systemd unit, and starts the service.
- **OtterWiki** is similarly provisioned via [Ansible](/glossary#ansible) from the same IaC repository.

### Wiki Write Flow

1. `curate_wiki` identifies changed files via git diff.
2. `_wiki_planner` reads source files (up to 4500 chars), queries RAG for context, and synthesizes a Markdown page via LLM.
3. `wiki_write` base64-encodes the content, SSHes to `orin-nano`, writes to `WIKI_REPO/<page>.md`, and commits.
4. OtterWiki serves the updated page at `http://wiki.home/<page>`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **IaC** | Infrastructure as Code — managing servers via declarative config (here, Ansible) |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents to ground LLM responses |
| **SHA** | Secure Hash Algorithm — a git commit identifier (e.g., `a1b2c3d`) |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **systemd** | Linux init system that manages services (start/stop/enable on boot) |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: scout (map/analyze) then surgeon (targeted edits) |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **HEAD** | The latest commit on the current branch in a Git repository |

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:17 AM EST.*
