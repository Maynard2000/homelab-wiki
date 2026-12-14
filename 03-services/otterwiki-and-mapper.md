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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates in a background daemon loop with the following key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos. When a new fingerprint is detected, it resets the cycle counter (max 2 cycles per commit).
- **Repo discovery:** Scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml` manifest. Archived projects are skipped.
- **State persistence:** All state (pending files, last curated timestamps, cursor position) is stored in `~/.cache/raphael_wiki_state.json`.
- **User-aware scheduling:** The `is_user_busy()` check pauses curation when active web tasks are running or the user has been active within the last 20 seconds.
- **Remote page listing:** Queries the wiki server via SSH to enumerate existing `.md` files up to 4 levels deep, enabling diff-based curation.

The `wiki_write` tool handles publishing: it base64-encodes Markdown content, SSHes into the wiki host, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`. Content is linted (minimum 10 characters, valid path) before transmission.

The `_wiki_planner` module selects an LLM endpoint by health-checking `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), falling back to agx-orin. It also queries the RAG service at `RAG_URL` for contextual retrieval during page synthesis.

### Raphael Mapper — Deployment Details

| Property | Value |
|----------|-------|
| Install directory | `/opt/raphael-mapper` |
| Python environment | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Framework | FastAPI |
| Ansible playbook | `homelab-iac/deploy_mapper.yml` |

The mapper supports a Python parser (`parsers/py_parser.py` via stdlib `ast`) that extracts structured code intelligence. It is entirely stateless—no database, no persistent storage—making it safe to restart at any time without data loss.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both are reachable on the `192.168.1.0/24` LAN. OtterWiki is exposed at `http://wiki.home` (resolved via local DNS/reverse proxy). The mapper is consumed internally by Raphael's tool-calling layer.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — enabled, running. Manages the OtterWiki process serving on port 8080.
- **`raphael-mapper.service`** — enabled, running. Manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user.

### Ansible Playbooks

Deployment is automated from `homelab-iac`:

- **`deploy_mapper.yml`** — Provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs dependencies, and configures the systemd unit.
- OtterWiki deployment follows the same Ansible-driven pattern from `homelab-iac`.

### SSH Wiring for Wiki Writes

The `wiki_write` tool connects via SSH using `SSH_KEY_PATH` and `SSH_USER` credentials to `WIKI_HOST`. The remote command sequence:

1. `mkdir -p` for the target directory
2. Base64-decode and write the Markdown file
3. `git add` and `git commit` with a descriptive message

Timeout is set to 15 seconds. The tool returns a confirmation URL (`http://wiki.home/<slug>`) on success.

### Curation Cycle Flow

1. `_refresh_pending_commits()` detects new file changes across repos
2. `_wiki_planner` synthesizes page content using LLM + RAG context
3. `wiki_write` publishes via SSH to `orin-nano`
4. State is saved; cycle counter increments
5. After 2 cycles per commit, the tool idles until new commits appear

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **FastAPI** | A modern Python web framework for building APIs, chosen for the mapper's async performance |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki page content from code and context |
| **SSH** | Secure Shell — encrypted protocol for remote command execution, used by `wiki_write` to publish pages |
| **systemd** | Linux init system responsible for starting, stopping, and monitoring services |
| **Ansible** | Declarative automation tool used to provision and configure servers from YAML playbooks |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" maps code structure cheaply, "Surgeon" makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected request/response shapes |
| **Config Key Map** | A structured extraction of configuration keys and their values from config files |
| **`PROJECT.yaml`** | A manifest file in a repo that declares wiki pages, source files, and metadata for curation |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:42 AM EST.*
