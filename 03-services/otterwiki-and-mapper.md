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

### Raphael Mapper Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Framework | FastAPI |
| Ansible playbook | `homelab-iac/deploy_mapper.yml` |

The mapper supports a **Python parser** (`parsers/py_parser.py` via stdlib `ast`) that extracts classes, functions, imports, and call relationships. It also produces Web Contract Maps and Config Key Maps for broader project introspection.

### OtterWiki Curation Pipeline

The `curate_wiki` tool operates as a background daemon with these key components:

- **State file:** `~/.cache/raphael_wiki_state.json` — tracks pending files, last-curated SHAs, and cursor position.
- **Repo scanning:** Monitors `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`.
- **Change detection:** Uses `git log` to diff against stored SHAs; caps pending files at 50.
- **LLM selection:** Probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, picking the first responsive instance.
- **RAG integration:** Queries `RAG_URL/search` for contextual hits to enrich synthesized pages.
- **Publishing:** `wiki_write` base64-encodes Markdown, SSHes into `orin-nano`, writes to `WIKI_REPO`, and commits as user `Raphael <raphael@homelab.local>`.
- **User-awareness:** Pauses curation when the user is actively interacting with Raphael (checks `web.TASKS` and a 20-second idle window).
- **Cycle cap:** Maximum 2 curation cycles per commit fingerprint to prevent runaway loops.

### Wiki Write Tool

`wiki_write` accepts `page` (relative path) and `content` (Markdown body). It validates the path via `lint_wiki_path`, enforces a minimum 10-character body via `lint_markdown`, then executes a remote shell command over SSH to create directories, decode content, stage, and commit. The tool returns a confirmation with the published URL.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both are reachable on `orin-nano`'s LAN IP (`192.168.1.116`). OtterWiki is fronted at `http://wiki.home` via DNS/reverse-proxy configuration elsewhere in the homelab.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start automatically on boot. The mapper runs under the unprivileged `raphael` system account with `nologin` shell for security isolation.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **Mapper:** `deploy_mapper.yml` provisions `/opt/raphael-mapper`, sets up the isolated venv, installs the systemd unit, and starts the service.
- **OtterWiki:** Managed via the broader `homelab-iac` playbook set; the wiki repo is initialized and the service configured to serve from `WIKI_REPO`.

### Curation Workflow (End-to-End)

1. A commit lands in `homelab-iac` or `lab-runner`.
2. `curate_wiki` detects the new SHA, identifies changed files.
3. For each file, it reads source (up to 4500 chars), queries RAG for context, and synthesizes a wiki page via LLM.
4. The page is published via `wiki_write` over SSH to `orin-nano`.
5. OtterWiki serves the updated page at `http://wiki.home`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt to ground responses. |
| **LLM** | Large Language Model — the AI model (hosted on `orin-nano` or `z170n`) used to synthesize wiki content from source code and RAG hits. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" uses the mapper to gather structured code summaries cheaply; "Surgeon" applies targeted edits based on those summaries. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **SSH** | Secure Shell — encrypted remote-login protocol used by `wiki_write` to push content to `orin-nano`. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash used to track which revisions have already been curated. |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **PROJECT.yaml** | A manifest file in a project directory that declares wiki page slugs, source files, and RAG queries for automated curation. |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads extracted by the mapper from web

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:56 PM EST.*
