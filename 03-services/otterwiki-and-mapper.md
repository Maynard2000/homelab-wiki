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

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, plus any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When the fingerprint changes, it resets the cycle counter and queues changed files.
- **Pending file queue:** Up to 50 files are tracked in `~/.cache/raphael_wiki_state.json`. Each commit triggers at most 2 curation cycles (`MAX_CYCLES_PER_COMMIT`).
- **User-awareness:** The daemon pauses when the user is active (checked via `web.TASKS` and a 20-second idle window) to avoid competing for resources.
- **LLM selection:** `_wiki_planner.py` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, picking whichever is available.
- **RAG enrichment:** Before synthesis, `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) for top-k context hits.
- **Publishing:** `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.

### Raphael Mapper — Parsers & Deployment

The mapper runs under an isolated Python `venv` at `/opt/raphael-mapper`, owned by the unprivileged `raphael` system user (`nologin` shell). Supported parsers include:

- **Python** (`parsers/py_parser.py` via stdlib `ast`): extracts imports, classes, functions, and call graphs.
- **Web Contract Map:** parses route definitions and API contracts.
- **Config Key Map:** extracts configuration keys and their usage sites.

The service is deployed via the Ansible playbook `~/homelab-iac/deploy_mapper.yml`.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is internal-only, consumed by Raphael's tool chain.

### Systemd Units

Both services use systemd units configured as `enabled` in `profile_infra.yaml`:

- **`otterwiki.service`** — starts on boot, serves the wiki on `:8080`.
- **`raphael-mapper.service`** — starts on boot, serves the FastAPI app on `:8003` from `/opt/raphael-mapper`.

### Ansible Playbooks

- **Mapper:** `homelab-iac/deploy_mapper.yml` provisions the venv, copies source, and enables the systemd unit.
- **Wiki:** OtterWiki is provisioned via the `homelab-iac` playbook suite; the `WIKI_REPO` path is referenced in `wiki_write.py` and `wiki_manage.py` for all remote file operations.

### SSH & Git Integration

All wiki writes go through `run_wiki_ssh()`, which uses `SSH_KEY_PATH` and `SSH_USER` from `config.py` to connect to `WIKI_HOST`. The `curate_wiki` daemon also uses SSH to list remote pages (`_list_remote_pages`) for cross-link and taxonomy management.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages startup, restart, and logging of daemons. |
| **Ansible** | An automation tool that provisions and configures servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant context from a vector store before sending a prompt to an LLM. |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source files and RAG hits. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout (mapper) gathers structured code summaries cheaply; Surgeon applies targeted edits. |
| **Web Contract Map** | A structured summary of API routes, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured inventory of configuration keys and where they are referenced in code. |
| **HEAD SHA** | The Git commit hash of the latest commit on a branch; used to detect new changes. |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution, used here for wiki file writes. |
| **nologin** | A shell that denies interactive login, used for service accounts that should never be logged into directly. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:00 AM EST.*
