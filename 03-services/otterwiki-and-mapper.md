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

Both units are set to `enabled` (start on boot) and confirmed `running` in the infrastructure profile (`profile_infra.yaml`).

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates automated wiki maintenance:

- **Repo scanning:** Watches `homelab-iac` (`IAC_DIR`), `lab-runner` (`RUNNER_DIR`), and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml` manifest.
- **Change detection:** Tracks `git_head` SHAs per repo; diffs since last known SHA yield a list of changed files. A fingerprint hash resets the cycle counter on new commits.
- **Page synthesis:** For each changed file, the planner reads source (up to 4,500 chars, redacted), queries the RAG service for context, and calls an LLM (preferring `agx-orin`, falling back to `z170n`) to generate structured Markdown.
- **Publishing:** `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **State:** Persisted at `~/.cache/raphael_wiki_state.json`—tracks pending files, last-curated timestamps, repo SHAs, and pause/resume status.
- **Safety:** Respects a user-busy lock (`is_user_busy`), caps at 2 curation cycles per commit, and merges up to 50 pending files.

### Raphael Mapper — Parsers & Contracts

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). Supported parsers include:

1. **Python** (`parsers/py_parser.py` via stdlib `ast`): extracts imports, classes, functions, and call graphs.
2. **Web Contract Map:** identifies API endpoints and their request/response shapes.
3. **Config Key Map:** catalogs configuration keys across YAML/env files.

The service is stateless—each request parses the target repo on the fly and returns structured JSON summaries.

## Deployment & Wiring

### Ansible & Systemd

| Component | Detail |
|-----------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Install path | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| OtterWiki unit | `otterwiki.service` (enabled) |
| Mapper unit | `raphael-mapper.service` (enabled) |

### Port Map (orin-nano)

| Service | Port |
|---------|------|
| OtterWiki | `8080` |
| Raphael Mapper | `8003` |
| Raphael RAG | `8002` |
| Raphael Router | `8085` |

### Wiki Write Flow

1. `wiki_write` receives `page` (relative path) and `content` (Markdown body).
2. Content is linted (min 10 chars), base64-encoded, and sent via SSH.
3. Remote command: `mkdir -p` → decode → write → `git add` → `git commit`.
4. Returns confirmation URL: `http://wiki.home/<page-slug>`.

### Curate Wiki Actions

The `curate_wiki` tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. It runs as a background daemon with a threading lock to prevent concurrent curation passes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground answers |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write files to `orin-nano` |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **SHA** | Secure Hash Algorithm — a unique commit identifier in Git (e.g., `a1b2c3d`) |
| **YAML** | YAML Ain't Markup Language — human-readable config format used in `PROJECT.yaml` and Ansible |
| **FastAPI** | A modern Python web framework used to build the mapper's REST API |
| **systemd** | The init system and service manager on Linux; manages `otterwiki.service` and `raphael-mapper.service` |
| **Ansible** | An automation tool for provisioning and configuring servers via YAML playbooks |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze), Surgeon (targeted edits) |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown pages |
| **PROJECT.yaml** | A manifest file that declares a project's wiki pages, source files, and domain for auto-curation |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads in a codebase |
| **Config Key Map** | A catalog of all configuration keys found across YAML, env, and other config files |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:43 AM EST.*
