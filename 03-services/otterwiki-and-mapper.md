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

### OtterWiki Curation Pipeline

The `curate_wiki` tool is the brain behind automated documentation. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, plus any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, it resets the cycle counter.
- **Pending file queue:** Up to 50 changed files are queued in `~/.cache/raphael_wiki_state.json`. Each commit triggers at most 2 curation cycles (`MAX_CYCLES_PER_COMMIT = 2`).
- **LLM selection:** The planner (`_wiki_planner.py`) probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints and picks the first responsive backend.
- **RAG enrichment:** Before synthesis, `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) to pull relevant context chunks.
- **User-awareness:** The daemon checks `is_user_busy()`—if Raphael has active web tasks or was recently active (< 20 s), curation yields.
- **Publishing:** `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.

### Raphael Mapper Internals

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper is entirely stateless—no database, no cache. Each request sends a repo path and receives a structured JSON summary. This keeps the service trivially restartable and safe to redeploy at any time.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on the LAN at `192.168.1.116`. OtterWiki is fronted by `http://wiki.home` via DNS/reverse-proxy.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app on port `8003`, running as the `raphael` system user.

Both are `enabled` at boot and confirmed `running` in the infrastructure profile.

### Ansible Playbooks

Deployment is fully codified in `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs the systemd unit, and starts the service.
- OtterWiki is similarly managed through Ansible roles in the same repository.

### SSH Publishing Flow

`wiki_write` uses `run_wiki_ssh()` with a 15-second timeout. The remote command chain:

1. `mkdir -p` for the target directory
2. Base64-decode and write the Markdown file
3. `git add` + `git commit` (skipped if no diff)

The `curate_wiki` daemon also uses SSH to list remote pages (`find . -name '*.md'`) for cross-linking and glossary updates.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit |
| **systemd** | Linux init system that manages services (start, stop, enable on boot) |
| **Ansible** | IT automation tool used to deploy and configure services declaratively |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout (analyze via mapper) then Surgeon (make targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`SCAN_ROOTS`** | Directories the curation daemon scans for `PROJECT.yaml` manifests |
| **`PROJECT.yaml`** | A manifest file in a project repo declaring wiki pages, source files, and metadata |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:54 AM EST.*
