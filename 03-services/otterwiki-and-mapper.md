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

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` reads each `PROJECT.yaml` manifest, extracts page slugs, associated source files, and RAG queries. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health` on each. Source files are read via `read_safe` (redacted, truncated at 4500 chars) and enriched with RAG context from `raphael-rag` (`port 8002`).
4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Post-Processing** — `_wiki_glossary` rebuilds a glossary page; `_wiki_architect` can optimize taxonomy via `reorganize` action.

State persists in `~/.cache/raphael_wiki_state.json`. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user tasks.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `homelab-iac/deploy_mapper.yml` |

The mapper exposes a FastAPI endpoint. Raphael's Scout & Surgeon pipeline calls it to get structured code summaries—imports, class hierarchies, function signatures, and call graphs—without loading full file contents into the LLM context window.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (used by curate) |
| Raphael Router | `8085` | HTTP |

All services bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS/reverse-proxy.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` to start on boot. The mapper runs under the unprivileged `raphael` system account.

### Ansible & Playbooks

Deployment is managed through `homelab-iac`. The mapper is deployed via `deploy_mapper.yml`. OtterWiki's infrastructure is similarly codified in the IaC repo. The `profile_infra.yaml` file serves as the authoritative inventory, listing expected services with their ports, units, and desired state—used for drift detection and periodic review.

### Wiki Write Flow (SSH)

`wiki_write` executes a remote command chain over SSH:

```
mkdir -p $WIKI_REPO/$(dirname page) → base64 decode → write file
→ git add → git commit (if diff exists)
```

This ensures atomic, version-controlled updates without requiring a running API on the wiki side.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **IaC** | Infrastructure as Code — managing servers via declarative config (Ansible playbooks) |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context from a vector store before LLM inference |
| **SSH** | Secure Shell — encrypted remote command execution protocol |
| **systemd** | Linux init system that manages service lifecycle (start, stop, restart, enable) |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads in a codebase |
| **Config Key Map** | A structured index of configuration keys and their locations across files |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **PROJECT.yaml** | A manifest file in a repo declaring its wiki pages, source files, and metadata for curation |
| **SHA** | Secure Hash Algorithm — a git commit identifier (short hex string) used to track changes |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:41 AM EST.*
