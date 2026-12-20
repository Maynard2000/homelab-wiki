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

1. **Commit detection** — `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any repo with a `PROJECT.yaml` under `SCAN_ROOTS` (`~/` and `~/projects`). Changed files are collected via `git_changed_files` (last 15 commits since last known SHA).
2. **Project discovery** — `_discover_project_repos` scans for `PROJECT.yaml` manifests, skipping archived projects. Each manifest declares `pages` with slugs, titles, RAG queries, and source file lists.
3. **LLM synthesis** — `_wiki_planner` picks an available LLM endpoint (tries `ORIN_LLM_URL` first, falls back to `Z170N_LLM_URL`) and generates page content. It also queries the RAG service (`RAG_URL/search`) for contextual knowledge hits.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary and linkifies terms across pages; `_wiki_architect` optimizes taxonomy.

State is persisted to `~/.cache/raphael_wiki_state.json`. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper exposes FastAPI endpoints that accept a repo path and return structured AST summaries, web contract maps (routes, middleware), and config key maps. It is stateless—no database, no caching layer—making it safe to restart at any time.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on the LAN at `192.168.1.116`. OtterWiki is fronted at `http://wiki.home` via DNS/reverse-proxy.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) set to `enabled` so they start on boot. The mapper runs under the unprivileged `raphael` system account.

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the venv, installs dependencies, and configures the systemd unit.
- **OtterWiki:** Deployed via the standard `homelab-iac` playbook set; the wiki repo is initialized on the target host.

### Wiki Write Flow (SSH)

`wiki_write` executes a remote shell command over SSH:

```
mkdir -p $WIKI_REPO/$(dirname <page>) &&
echo <base64> | base64 -d > $WIKI_REPO/<page> &&
cd $WIKI_REPO &&
git add <page> && git commit -m "Raphael: update <page>"
```

This ensures every wiki edit is atomic, version-controlled, and attributable.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for the mapper's lightweight HTTP layer. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given retrieved context (from a vector DB) before generating a response. |
| **LLM** | Large Language Model — the AI model used to synthesize wiki page content from source files and RAG hits. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: *Scout* (map/understand code cheaply via the mapper) then *Surgeon* (make targeted edits). |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuring servers using declarative YAML playbooks. |
| **SSH** | Secure Shell — encrypted remote-login protocol used by `wiki_write` to push pages to `orin-nano`. |
| **`PROJECT.yaml`** | A manifest file in a repo that declares wiki page slugs, source files, and metadata for automated curation. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown pages. |
| **`nologin`** | A shell assigned to service accounts that prevents interactive login, improving security. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:54 AM EST.*
