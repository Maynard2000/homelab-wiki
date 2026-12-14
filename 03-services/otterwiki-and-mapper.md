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

Both units are set to `enabled` (start on boot) and confirmed `running` in `profile_infra.yaml`.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates an automated documentation loop:

1. **Commit detection** — `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac` (`IAC_DIR`), `lab-runner` (`RUNNER_DIR`), and any project under `SCAN_ROOTS` that contains a `PROJECT.yaml`. Changed files are diffed against the last known SHA.
2. **Project discovery** — `_discover_project_repos` scans `SCAN_ROOTS` (home directory and `~/projects`) for `PROJECT.yaml` manifests. Each manifest declares pages with slugs, titles, RAG queries, and source file lists. Archived projects are skipped.
3. **LLM synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `ORIN_LLM_URL` on `agx-orin`, falling back to `Z170N_LLM_URL` on `z170n`) by health-checking `/health`. It queries the RAG service (`RAG_URL`) for context, reads source files (capped at 4,500 chars each), and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume status. A fingerprint of all HEAD SHAs resets the cycle counter on new commits (max 2 cycles per commit).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing (extracting classes, functions, imports, and call graphs) plus Web Contract Maps and Config Key Maps for broader project intelligence.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS. The mapper is consumed internally by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start automatically on boot. The mapper runs under the unprivileged `raphael` system account.

### Ansible & Playbooks

Deployment is managed through `homelab-iac`. The mapper is deployed via `deploy_mapper.yml`, which provisions the `/opt/raphael-mapper` directory, sets up the Python virtual environment, and installs the systemd unit. OtterWiki is similarly managed through the IaC repository.

### Wiki Write Flow (SSH)

The `wiki_write` tool executes a remote command over SSH:

```
mkdir -p $WIKI_REPO/$(dirname <page>) &&
echo <base64> | base64 -d > $WIKI_REPO/<page> &&
cd $WIKI_REPO &&
git add <page> && git commit -m "Raphael: update <page>"
```

This ensures every wiki edit is version-controlled and traceable.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM output |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **IaC** | Infrastructure as Code — managing server configs declaratively via code (Ansible playbooks) |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit |
| **HEAD** | The latest commit on the current branch in a Git repository |
| **SSH** | Secure Shell — encrypted remote terminal protocol used for wiki publishing |
| **DNS** | Domain Name System — translates human-readable names like `wiki.home` to IP addresses |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structure, "Surgeon" makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their signatures |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **systemd** | Linux init system that manages service lifecycle (start, stop, restart, enable) |
| **FastAPI** | A modern Python web framework used to build the mapper's HTTP API |
| **PROJECT.yaml** | A manifest file declaring a project's wiki pages, source files, and metadata for curation |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:26 AM EST.*
