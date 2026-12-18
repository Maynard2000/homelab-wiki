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

The `curate_wiki` tool is the automation engine behind the wiki. It operates as a background daemon with these key behaviors:

- **Commit detection:** Tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any project under `SCAN_ROOTS` (`~/`, `~/projects/`) that contains a `PROJECT.yaml`. A fingerprint of all HEADs is computed; when it changes, changed files are queued.
- **Pending queue:** Up to 50 files are held in `pending_files` within a state file at `~/.cache/raphael_wiki_state.json`. Each commit triggers at most 2 curation cycles (`MAX_CYCLES_PER_COMMIT`).
- **User-awareness:** The daemon pauses when the user is active (detected via in-flight web tasks or recent activity within 20 seconds) to avoid resource contention.
- **LLM selection:** `_wiki_planner.py` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, picking whichever is reachable first.
- **RAG enrichment:** Before synthesis, `query_rag()` hits the RAG service (`raphael-rag`, port `8002`) for contextual hits relevant to the changed files.
- **Publishing:** `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing (extracting imports, classes, functions, and call graphs) and is designed to be extended with additional parsers for other languages and contract types.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` via DNS/reverse-proxy. The mapper is internal-only, consumed by Raphael's tool layer.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user on port `8003`.

Both are `enabled` for boot persistence and confirmed `running`.

### Ansible Playbooks

Deployment is fully automated from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs the systemd unit, and starts the service.
- OtterWiki deployment follows the same Ansible-driven pattern from `homelab-iac`.

### Wiki Write Flow (SSH)

The `wiki_write` tool executes a remote command chain over SSH:

1. `mkdir -p` the target directory inside `WIKI_REPO`
2. Decode base64 content and write the `.md` file
3. `git add` and `git commit` with message `Raphael: update <page>`

This ensures every automated edit is tracked in Git history with a clear author attribution.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs generation. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are retrieved from a vector store and injected into an LLM prompt to ground responses in factual data. |
| **venv** | Python virtual environment — an isolated directory with its own Python interpreter and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages startup, shutdown, and lifecycle of daemons via unit files. |
| **Ansible** | An automation tool for configuration management and application deployment, using YAML playbooks to describe desired system state. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: the "Scout" phase uses `raphael-mapper` to gather structured code summaries cheaply; the "Surgeon" phase applies targeted edits based on that intelligence. |
| **HEAD** | In Git, a pointer to the latest commit on the current branch; used by `curate_wiki` to detect new changes. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution, used by `wiki_write` to publish pages to `orin-nano`. |
| **base64** | A binary-to-text encoding scheme; used to safely transmit Markdown content over SSH without shell-escaping issues. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted by the mapper for rapid code comprehension. |
| **Config Key Map** | A structured extraction of configuration keys and their values from config files, enabling quick environment audits. |
| **PROJECT.yaml** | A manifest file in a repository that declares project metadata, wiki page slugs, and source files to scan for automated documentation. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:16 PM EST.*
