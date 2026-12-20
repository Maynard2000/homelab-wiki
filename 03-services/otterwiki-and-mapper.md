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

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files.
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` (`~/` and `~/projects`), reads each `PROJECT.yaml`, and extracts page slugs, titles, RAG queries, and source file lists. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health` on each. It reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes to `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary and linkifies terms across pages. `_wiki_architect` optimizes taxonomy.

State is persisted in `~/.cache/raphael_wiki_state.json`, tracking pending files, last-curated timestamps, and a commit fingerprint. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged system user `raphael` (shell: `nologin`). It supports:

- **Python parser** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — maps API endpoints and contracts.
- **Config Key Map** — extracts configuration keys and their usage.

The Ansible playbook `~/homelab-iac/deploy_mapper.yml` handles full deployment.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on `orin-nano`'s LAN address `192.168.1.116`. OtterWiki is fronted by the `wiki.home` hostname.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) set to `enabled` for boot persistence. The mapper runs as the `raphael` system user for security isolation.

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` — provisions the venv, copies source, configures the systemd unit.
- **OtterWiki:** Deployed via `homelab-iac` playbooks; the wiki repo is managed on the target host.

### SSH & Wiki Write Path

`wiki_write` uses `run_wiki_ssh` with a 15-second timeout. The remote command creates directories, decodes base64 content, stages the file, and commits only if there's a diff (`git diff --cached --quiet`). The `curate_wiki` tool also uses SSH with `BatchMode=yes` and a 5-second connect timeout to list remote pages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's HTTP endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — here refers to a Git commit hash (e.g., `abc123f`) uniquely identifying a repository state. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt to ground its answers. |
| **LLM** | Large Language Model — the AI model (hosted on `agx-orin` or `z170n`) used to synthesize wiki content from source code and RAG hits. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool that provisions and configures servers using declarative YAML playbooks. |
| **SSH** | Secure Shell — encrypted remote-login protocol used by `wiki_write` to push Markdown files to `orin-nano`. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for a compact structural summary, then "Surgeon" makes targeted edits—avoiding full-file reads. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected request/response shapes extracted by the mapper. |
| **Config Key Map** | A structured extraction of configuration keys and their locations in source code, produced by the mapper. |
| **`PROJECT.yaml`** | A manifest file in a project directory declaring its wiki pages, source files, and metadata for automated curation. |
| **base64** | A binary-to-text encoding scheme; `wiki_write` encodes Markdown content as base64 to safely transmit it over SSH without shell-escaping issues. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:24 AM EST.*
