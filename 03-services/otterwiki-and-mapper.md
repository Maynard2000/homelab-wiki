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

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, and any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new commit lands, it queues changed files into `pending_files` (capped at 50).
- **Cycle limiting:** Processes at most `MAX_CYCLES_PER_COMMIT = 2` synthesis cycles per commit to avoid runaway LLM usage.
- **User-awareness:** The `is_user_busy()` check pauses curation when Raphael has active tasks or the user has been active within the last 20 seconds.
- **State persistence:** All state (pending files, last curated timestamps, repo SHAs) is stored in `~/.cache/raphael_wiki_state.json`.
- **Remote page listing:** Queries the wiki server via SSH (`ssh -i SSH_KEY_PATH user@WIKI_HOST`) to enumerate existing `.md` files up to 4 levels deep.

The `wiki_write` tool handles publishing: it base64-encodes the Markdown body, SSHes into the wiki host, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`. Content is linted (minimum 10 characters, valid path) before upload.

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It exposes a FastAPI app on port `8003`.

**Supported parsers:**

| Parser | Module | Extracts |
|--------|--------|----------|
| Python | `parsers/py_parser.py` (stdlib `ast`) | Imports, classes, functions, call graphs |
| Web Contracts | Contract map builder | Route definitions, request/response shapes |
| Config Keys | Config key map builder | Key-value config structures |

The Python parser leverages the standard library `ast` module—no external dependencies for parsing—keeping the service lightweight and stateless.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `~/homelab-iac/deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — runs the OtterWiki application on port `8080`, state `enabled`.
- **`raphael-mapper.service`** — runs the FastAPI app on port `8003`, state `enabled`.

### Network & Access

- OtterWiki is reachable at `http://wiki.home:8080` (or via reverse proxy on standard HTTP).
- Raphael Mapper is reachable at `orin-nano:8003` for internal API calls from the `lab-runner` Scout & Surgeon pipeline.
- Wiki writes use SSH with key-based auth (`SSH_KEY_PATH`, `SSH_USER`, `WIKI_HOST` from `config.py`).

### LLM & RAG Integration

The curation pipeline (`_wiki_planner.py`) selects an LLM endpoint by health-checking `ORIN_LLM_URL` (agx-orin) then `Z170N_LLM_URL` (z170n), falling back to `ORIN_LLM_URL`. It also queries the RAG service (`RAG_URL/search`) with top-k results to ground synthesized pages in existing knowledge.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **SHA** | Secure Hash Algorithm — here refers to a Git commit hash (unique identifier) |
| **RAG** | Retrieval-Augmented Generation — querying a vector store for relevant context before LLM generation |
| **LLM** | Large Language Model — AI model used to synthesize wiki content from source code |
| **systemd** | Linux init system that manages services (start/stop/enable on boot) |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout (analyze via mapper) then Surgeon (make targeted edits) |
| **Web Contract Map** | A structured summary of HTTP routes, methods, and request/response schemas |
| **Config Key Map** | A structured extraction of configuration key-value pairs from source files |
| **`WIKI_REPO`** | The Git repository path on the wiki server where `.md` pages are stored and versioned |
| **`SCAN_ROOTS`** | Directories scanned for `PROJECT.yaml` manifests to auto-discover projects for wiki curation |
| **`PROJECT.yaml`** | A manifest file declaring a project's wiki pages, source files, and metadata |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:38 AM EST.*
