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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, and any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, it resets the cycle counter.
- **Pending file queue:** Up to 50 changed files are queued in `~/.cache/raphael_wiki_state.json`. Each commit triggers at most 2 curation cycles (`MAX_CYCLES_PER_COMMIT`).
- **User-awareness:** The daemon pauses curation when the user is actively interacting with Raphael (checks for in-flight web tasks or recent activity within 20 seconds).
- **LLM selection:** `_wiki_planner.py` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, picking whichever is available.
- **RAG integration:** The planner queries the RAG service (`raphael-rag` on port `8002`) for contextual hits to ground synthesized pages.

### `wiki_write` — Publishing Mechanism

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content, SSHes into `WIKI_HOST`, writes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### `raphael-mapper` — Deployment Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (nologin) |
| Ansible playbook | `deploy_mapper.yml` |
| Parser | `parsers/py_parser.py` (stdlib `ast`) |

The mapper supports Python parsing via the standard library `ast` module, extracting imports, classes, functions, and call relationships. It also generates Web Contract Maps and Config Key Maps for broader project intelligence.

## Deployment & Wiring

### Ansible Playbooks

- **OtterWiki:** Deployed via Ansible from `homelab-iac`. The service listens on port `8080` and is managed by `otterwiki.service`.
- **Raphael Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`. The playbook installs to `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, and configures `raphael-mapper.service`.

### Port Map (orin-nano)

| Service | Port | State |
|---------|------|-------|
| OtterWiki | `8080` | running |
| Raphael Mapper | `8003` | running |
| Raphael RAG | `8002` | running |
| Raphael Router | `8085` | running |

### SSH Wiring for Wiki Writes

The `wiki_write` tool connects via SSH using `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` from `config.py`. The remote command creates directories as needed (`mkdir -p`), decodes base64 content into the target `.md` file, and performs a git commit. The `curate_wiki` daemon uses the same SSH credentials to list remote pages (`find . -name '*.md'`) for taxonomy management.

### Systemd Units

Both services are `enabled` at boot. The `raphael-mapper.service` runs under the unprivileged `raphael` user account. OtterWiki runs as its own systemd unit on port `8080`. Neither service requires manual intervention under normal operation—Ansible handles re-deployment, and systemd handles restart-on-failure.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and injects them into an LLM prompt to ground responses in factual data. |
| **LLM** | Large Language Model — the AI model (e.g., running on `orin-nano` or `z170n`) that synthesizes wiki content from source files and RAG hits. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution; used here to write wiki pages and list remote files. |
| **systemd** | Linux init system and service manager — handles starting, stopping, and monitoring long-running services like OtterWiki and the mapper. |
| **Ansible** | Declarative IT automation tool — used to deploy and configure services across the homelab from YAML playbooks. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: "Scout" uses the mapper to understand code structure cheaply, "Surgeon" makes targeted edits based on that intelligence. |
| **Web Contract Map** | A structured summary of API endpoints, routes, and expected request/response shapes extracted from a web project. |
| **Config Key Map** | A structured inventory of configuration keys and their values/defaults extracted from config files across a project. |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages; every write is a git commit. |
| **PROJECT.yaml** | A manifest file in a project directory that declares wiki page slugs, source files, and R

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:25 AM EST.*
