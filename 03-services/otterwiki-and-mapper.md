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

The `curate_wiki` tool orchestrates a multi-stage pipeline:

1. **Commit Detection** — `_wiki_planner.py` tracks `git_head` SHAs for each watched repo (`homelab-iac`, `lab-runner`, and any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, changed files are queued (up to 50 pending).
2. **RAG Enrichment** — `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) to pull relevant context chunks for each changed file.
3. **LLM Synthesis** — The planner picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) and generates structured Markdown.
4. **Publishing** — `wiki_write` base64-encodes the content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary.py` rebuilds a glossary and linkifies terms across pages.

State is persisted at `~/.cache/raphael_wiki_state.json`. The curation loop respects a user-busy check (`is_user_busy()`) and caps at `MAX_CYCLES_PER_COMMIT = 2` to avoid runaway loops.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Deploy playbook | `homelab-iac/deploy_mapper.yml` |

The mapper supports Python [AST](/glossary#ast) extraction (classes, functions, imports, call graphs) and is designed to be extended with additional language parsers. It runs as a lightweight FastAPI app—no database, no persistent state.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is accessed internally by Raphael's tool layer—no external DNS entry needed.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user.

Both are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot.

### Ansible Playbooks

Deployment is driven from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.
- OtterWiki deployment follows the same Ansible pattern from `homelab-iac`.

### Wiki Write Flow (SSH)

The `wiki_write` tool executes a remote command over SSH:

```
mkdir -p $WIKI_REPO/$(dirname <page>) &&
echo <base64> | base64 -d > $WIKI_REPO/<page> &&
cd $WIKI_REPO &&
git add <page> && git commit -m "Raphael: update <page>"
```

This ensures every wiki edit is atomic, version-controlled, and attributable to Raphael.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for the mapper due to its async support and auto-generated docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt for better accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on `agx-orin` or `z170n`) used to synthesize wiki content from source code and RAG hits. |
| **systemd** | The init system and service manager on Linux; units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks are YAML files describing desired system state. |
| **SSH** | Secure Shell — encrypted remote-access protocol used by `wiki_write` to push files to `orin-nano`. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structured code summaries; "Surgeon" applies targeted edits based on that intelligence. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and schemas extracted by the mapper from web-framework source code. |
| **Config Key Map** | A structured extraction of configuration keys and their values/defaults from config files, parsed by the mapper. |
| **`PROJECT.yaml`** | A manifest file in a project directory that declares wiki page slugs, relevant source files, and RAG queries for automated curation. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:53 PM EST.*
