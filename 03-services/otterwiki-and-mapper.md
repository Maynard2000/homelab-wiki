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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. Changed files are queued (up to 50 pending).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest can declare `pages` with slugs, titles, RAG queries, and source files.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) and synthesizes page content from source files, RAG hits, and git diffs.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across all pages.

The daemon respects a user-busy check (`is_user_busy`): if Raphael is actively handling tasks, curation pauses to avoid resource contention. State is persisted to `~/.cache/raphael_wiki_state.json` with fields for `paused`, `pending_files`, `last_curated`, `repo_shas`, and `commit_fingerprint`.

### Raphael Mapper — Parsers & Endpoints

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It exposes a FastAPI app with these parser modules:

| Parser | Module | Extracts |
|--------|--------|----------|
| Python | `parsers/py_parser.py` | AST via stdlib `ast` |
| Web Contracts | (contract map) | Routes, endpoints |
| Config Keys | (config map) | Key-value pairs |

The service is stateless—each request parses the target repo on the fly and returns structured JSON. No database or persistent cache is involved.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper systemd user | `raphael` (system, `nologin`) |
| Wiki systemd unit | `otterwiki.service` |
| Mapper systemd unit | `raphael-mapper.service` |

Both units are `enabled` at boot. The Ansible playbook handles venv creation, file copy, and systemd unit registration for the mapper. OtterWiki is deployed separately but also managed through `homelab-iac`.

### Port Map (orin-nano)

| Service | Port |
|---------|------|
| OtterWiki | `8080` |
| Raphael Mapper | `8003` |
| Raphael RAG | `8002` |
| Raphael STT | `8001` |
| Raphael Router | `8085` |
| Qdrant | `6333` |
| NFS Server | `2049` |

### SSH Publishing Path

`wiki_write` connects via SSH using the key at `SSH_KEY_PATH` as `SSH_USER@WIKI_HOST`. The remote command creates directories, decodes base64 content, stages the file, and commits only if the diff is non-empty. The `curate_wiki` daemon also uses SSH to list remote pages (`find . -name '*.md'`) for reconciliation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuration management; playbooks (YAML) describe desired server state. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and feeding them to an LLM for grounded answers. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: *Scout* (mapper queries to understand structure cheaply) then *Surgeon* (targeted edits). |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash used to detect new changes since the last scan. |
| **base64** | A binary-to-text encoding scheme; `wiki_write` encodes Markdown this way to safely transfer content over SSH. |
| **PROJECT.yaml** | A manifest file in a repo declaring its wiki pages, source files, and metadata for automated curation. |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **nologin** | A shell (`/usr/sbin/nologin`) that denies interactive login, used for service accounts like `raphael`. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:01 PM EST.*
