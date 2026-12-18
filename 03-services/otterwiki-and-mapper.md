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

1. **Commit Detection** — `_refresh_pending_commits()` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos()` walks `SCAN_ROOTS` (`~/` and `~/projects/`) for `PROJECT.yaml` manifests. Each manifest declares `pages` with slugs, titles, source files, and RAG queries. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint (tries `ORIN_LLM_URL` first, falls back to `Z170N_LLM_URL`) and generates page content from source files and RAG hits.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary.py` rebuilds glossary anchors and linkifies markdown across pages.

State is persisted to `~/.cache/raphael_wiki_state.json`, tracking pending files, last-curated timestamps, repo SHAs, and pause/resume flags. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy()`) prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |
| Python parser | `parsers/py_parser.py` (stdlib `ast`) |

The mapper supports Python source parsing via the standard library `ast` module, extracting imports, classes, functions, and call relationships. It also produces Web Contract Maps and Config Key Maps for broader project introspection.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS/reverse-proxy. The mapper is consumed internally by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start on boot. The mapper runs under the unprivileged `raphael` system account.

### Ansible & Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — Provisions `/opt/raphael-mapper`, creates the `venv`, installs the `raphael` system user, and deploys the systemd unit.
- **OtterWiki** — Deployed via its own Ansible role within `homelab-iac`.

### Wiki Write Flow (SSH)

The `wiki_write` tool executes a remote command over SSH:

```
mkdir -p $WIKI_REPO/$(dirname <page>)
echo <base64> | base64 -d > $WIKI_REPO/<page>
cd $WIKI_REPO && git add <page> && git commit -m "Raphael: update <page>"
```

This ensures every wiki edit is version-controlled and attributable.

### Curation Cycle Limits

`MAX_CYCLES_PER_COMMIT = 2` prevents runaway LLM usage. When a new commit fingerprint is detected, the cycle counter resets, allowing up to two curation passes per commit batch before pausing until the next change.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's HTTP endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool for configuration management and application deployment using YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before asking an LLM to generate an answer, improving accuracy. |
| **Scout & Surgeon** | Raphael's code-editing pattern: a "scout" phase (mapper queries for structured summaries) followed by a "surgeon" phase (targeted edits based on that intelligence). |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their expected inputs/outputs extracted from source code. |
| **Config Key Map** | A structured inventory of configuration keys and their values/defaults extracted from source code. |
| **`PROJECT.yaml`** | A manifest file in a repository that declares project metadata, wiki page slugs, source files, and RAG queries for automated curation. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`SCAN_ROOTS`** | Directories (`~/` and `~/projects/`) that `curate_wiki` scans for `

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:03 PM EST.*
