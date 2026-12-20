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

The `curate_wiki` tool orchestrates an automated documentation loop:

1. **Commit detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **LLM synthesis** — `_wiki_planner` picks a healthy LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL` via `/health` probe), reads source files (truncated to 4 500 chars), queries the RAG service for context, and generates Markdown.
3. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `WIKI_HOST`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **State tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` persists pending files, last-curated timestamps, repo SHAs, and a commit fingerprint to avoid redundant cycles.

The tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user tasks.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper exposes a FastAPI interface. Raphael's Scout & Surgeon pipeline calls it to extract structured code summaries—imports, class hierarchies, function signatures, and call graphs—without loading full file contents into the LLM context window.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS/reverse-proxy. The mapper is consumed internally by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start automatically on boot. The mapper runs under the unprivileged `raphael` system account.

### Ansible & Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `venv`, installs the `raphael` system user, and enables `raphael-mapper.service`.
- **OtterWiki** — deployed via its own Ansible role within `homelab-iac`; the `WIKI_REPO` Git directory is initialized and served on port `8080`.

### Wiki Write Flow (SSH)

`wiki_write` executes a remote command over SSH:

```
mkdir -p $WIKI_REPO/$(dirname <page>)
echo <base64> | base64 -d > $WIKI_REPO/<page>
cd $WIKI_REPO && git add <page> && git commit -m "Raphael: update <page>"
```

This ensures every wiki edit is version-controlled and traceable.

### Curation Scan Roots

`_wiki_planner` scans `SCAN_ROOTS` (home directory and `~/projects`) for `PROJECT.yaml` manifests. Each manifest can declare pages with slugs, titles, RAG queries, and source file lists, enabling project-specific wiki page generation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **RAG** | Retrieval-Augmented Generation — querying a vector store for context before LLM generation |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **systemd** | Linux init system that manages services (start, stop, enable on boot) |
| **Ansible** | Automation tool for configuring and deploying servers via YAML playbooks |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout (analyze via mapper) then Surgeon (apply targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **commit fingerprint** | A SHA-1 hash of all repo HEADs, used to detect when new commits warrant a curation cycle |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **PROJECT.yaml** | A manifest file in a project directory declaring wiki pages, source files, and metadata for automated curation |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:37 PM EST.*
