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

The `curate_wiki` tool orchestrates a multi-step loop:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` (`~/` and `~/projects/`), reads each `PROJECT.yaml`, skips archived projects, and extracts page slugs, titles, RAG queries, and source file lists.
3. **LLM Synthesis** — `_pick_llm_url` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), selecting whichever responds. The planner reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and synthesizes Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes to `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across all pages. `_wiki_architect` can optimize taxonomy via `optimize_taxonomy`.

State persists in `~/.cache/raphael_wiki_state.json`. The tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. A work lock and user-busy check (`is_user_busy`) prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It exposes a FastAPI app and supports:

- **Python parser** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — identifies API endpoints and contracts.
- **Config Key Map** — surfaces configuration keys across files.

The Ansible playbook `~/homelab-iac/deploy_mapper.yml` handles full deployment.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on `orin-nano`'s LAN IP `192.168.1.116`. OtterWiki is fronted at `http://wiki.home` via DNS/reverse-proxy.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) set to `enabled` for boot persistence. The mapper runs as the `raphael` system user for security isolation.

### Ansible & Playbooks

Deployment is managed from `homelab-iac`:

- **Mapper:** `deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the venv, installs the systemd unit, and starts the service.
- **OtterWiki:** Managed via its own Ansible role within `homelab-iac`.
- **Profile tracking:** `profile_infra.yaml` records expected service state (port, unit, `enabled`/`running`) for drift detection.

### Wiki Write Flow (SSH)

`wiki_write` executes a single remote command over SSH:

```
mkdir -p $WIKI_REPO/$(dirname page) &&
echo <base64> | base64 -d > $WIKI_REPO/page &&
cd $WIKI_REPO &&
git add page && git commit -m "Raphael: update page"
```

This ensures atomic file creation and Git commit in one round-trip with a 15-second timeout.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for the mapper's async, type-safe HTTP interface. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `enabled` means the service starts automatically on boot. |
| **Ansible** | An automation tool for provisioning and configuration management, used here to deploy services declaratively. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt to ground responses. |
| **LLM** | Large Language Model — the AI model used by `curate_wiki` to synthesize Markdown pages from source code and RAG context. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structured code summaries; "Surgeon" applies targeted edits based on those summaries. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected request/response shapes extracted from source code. |
| **Config Key Map** | A structured inventory of configuration keys found across a project's files, useful for auditing and documentation. |
| **`PROJECT.yaml`** | A manifest file in a repo that declares its wiki pages, source files, and metadata for automated curation. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:11 PM EST.*
