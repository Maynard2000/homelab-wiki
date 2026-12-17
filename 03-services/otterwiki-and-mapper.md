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

The `curate_wiki` tool orchestrates a multi-step pipeline:

1. **Commit detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`.
2. **File discovery** — `git_changed_files` lists files modified in the last 15 commits since the stored SHA.
3. **LLM synthesis** — `_wiki_planner` picks an available LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL` via health-check), reads source files (up to 4,500 chars each, redacted), queries RAG for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary page; `_wiki_architect` optimizes taxonomy.

State is capped at 50 pending files, max 2 curation cycles per commit, and the tool pauses when the user is active (checked via `web.TASKS`).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (nologin) |
| Playbook | `deploy_mapper.yml` |

Supported parsers include a Python parser (`parsers/py_parser.py` via stdlib `ast`) that extracts imports, classes, functions, and call graphs. The service also produces Web Contract Maps and Config Key Maps for non-Python assets.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both are reachable on the `192.168.1.0/24` LAN. OtterWiki is fronted at `http://wiki.home` (DNS/reverse-proxy resolves to `orin-nano`).

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start on boot. The mapper runs under the unprivileged `raphael` system account.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **OtterWiki** — deployed via the standard Ansible playbook suite in `homelab-iac`.
- **Raphael Mapper** — deployed via `~/homelab-iac/deploy_mapper.yml`, which provisions `/opt/raphael-mapper`, creates the `venv`, sets up the `raphael` user, and installs the systemd unit.

### SSH Publishing Path

`wiki_write` connects to `orin-nano` using `SSH_KEY_PATH` and `SSH_USER` (from `config.py`). It creates directories as needed (`mkdir -p`), decodes the base64 payload, stages the file, and commits only if there's a diff (`git diff --cached --quiet`). The timeout is 15 seconds.

### Curation State

The `curate_wiki` state file at `~/.cache/raphael_wiki_state.json` tracks:

- `paused` — boolean flag
- `pending_files` — queue of `repo/filename` strings
- `last_curated` — map of slug → timestamp
- `repo_shas` — last-known HEAD per repo
- `commit_fingerprint` — SHA-1 of all HEADs combined, used to detect new commits

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `a1b2c3d`) uniquely identifying a repository state. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt for better accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on `orin-nano` or `z170n`) used to synthesize wiki content from source code. |
| **systemd** | The init system and service manager on Linux; units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying servers using YAML playbooks. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" uses the mapper to gather structured code summaries cheaply; "Surgeon" applies targeted edits based on those summaries. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted by the mapper. |
| **Config Key Map** | A structured summary of configuration keys and their locations, extracted by the mapper. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`SCAN_ROOTS`** | Directories (`~`, `~/projects`) that `curate_wiki` scans for

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:21 PM EST.*
