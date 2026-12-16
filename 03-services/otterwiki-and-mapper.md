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

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml`. It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files. A fingerprint hash detects new commits and resets the cycle counter.
2. **Project Discovery** — `_discover_project_repos` reads `PROJECT.yaml` manifests for active (non-archived) projects, extracting page slugs, titles, RAG queries, and source file lists.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/v1/health`. Source files are read via `read_safe` (redacted, capped at 4,500 chars), and RAG context is pulled from the `raphael-rag` service at `RAG_URL/search`.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across pages. `_wiki_architect` optimizes taxonomy via `load_manifest`.

State is persisted to `~/.cache/raphael_wiki_state.json`, tracking pending files, last-curated timestamps, and a cursor position. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from running while the user is actively chatting.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing (extracting classes, functions, imports, and call graphs) and is designed to be extended with additional parsers for web contracts and config key maps.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on `orin-nano`'s LAN IP `192.168.1.116`. OtterWiki is fronted at `http://wiki.home` via DNS/reverse-proxy.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) set to `enabled` for boot persistence. The mapper runs under the unprivileged `raphael` system account.

### Ansible & Playbooks

Deployment is managed through `homelab-iac`. The mapper is deployed via `deploy_mapper.yml`, which provisions the `/opt/raphael-mapper` directory, sets up the Python virtual environment, and installs the systemd unit. OtterWiki is similarly managed through the IaC repository's Ansible playbooks.

### SSH Publishing Path

`wiki_write` connects to `orin-nano` using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. It executes a remote command that creates directories, decodes base64 content, and runs `git add` + `git commit` inside `WIKI_REPO`. The `run_wiki_ssh` helper enforces a 15-second timeout.

### Curation Cycle Limits

`MAX_CYCLES_PER_COMMIT` is set to `2`, meaning each new commit triggers at most two curation passes before the system waits for the next fingerprint change. The pending file queue is capped at 50 entries to prevent runaway processing.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **IaC** | Infrastructure as Code — managing servers via declarative config files (here, Ansible) |
| **LLM** | Large Language Model — the AI model used to synthesize wiki page content |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context from a vector store before generating text |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit (e.g., `a1b2c3d`) |
| **SSH** | Secure Shell — encrypted remote-login protocol used to publish wiki pages |
| **systemd** | Linux init system that starts, stops, and monitors services like `otterwiki.service` |
| **venv** | Python virtual environment — an isolated directory for Python packages, used by the mapper |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" maps code structure cheaply, "Surgeon" makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads in a codebase |
| **Config Key Map** | A structured summary of configuration keys and their values across a project |
| **`PROJECT.yaml`** | A manifest file in a repo that declares its wiki pages, source files, and domain for curation |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown pages |
| **F

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:47 AM EST.*
