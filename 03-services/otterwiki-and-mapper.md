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

The `curate_wiki` tool orchestrates automated documentation. Its workflow:

1. **Commit detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git HEAD` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **Project discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest declares `pages` with slugs, titles, source files, and RAG queries.
3. **LLM synthesis** — `_wiki_planner` picks an available LLM endpoint (tries `ORIN_LLM_URL` first, falls back to `Z170N_LLM_URL`) and generates page content from source files and RAG hits.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary` rebuilds glossary anchors and linkifies pages after each cycle.

State persists in `~/.cache/raphael_wiki_state.json`. A work lock and user-busy check (`is_user_busy`) prevent curation from competing with active Raphael sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (nologin) |
| Ansible playbook | `deploy_mapper.yml` |
| Python parser | `parsers/py_parser.py` (stdlib `ast`) |

The mapper exposes FastAPI endpoints that accept a repo path and return structured JSON: symbol tables, import graphs, and config key maps. It is entirely stateless—no database, no caching layer.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both are reachable on the `192.168.1.0/24` LAN. OtterWiki is fronted by `http://wiki.home` (DNS/reverse-proxy resolves to `orin-nano`).

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they survive reboots. The mapper runs under the unprivileged `raphael` system account.

### Ansible Playbooks

Deployment is driven from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the venv, installs dependencies, and enables the systemd unit.
- OtterWiki is similarly managed through `homelab-iac` playbooks targeting `orin-nano`.

### Wiki Write Path

The `wiki_write` tool executes a remote command sequence over SSH:

```
mkdir -p $WIKI_REPO/$(dirname page) → base64 decode → write file → git add → git commit
```

It enforces path validation (`lint_wiki_path`), minimum content length (10 chars via `lint_markdown`), and a 15-second timeout. The returned URL strips the `.md` extension for clean browsing.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for the mapper's lightweight HTTP layer. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; handles starting, stopping, and enabling services at boot. |
| **Ansible** | An automation tool that provisions and configures servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant document chunks into an LLM to ground its answers. |
| **LLM** | Large Language Model — the AI model used by `curate_wiki` to synthesize documentation from source code. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (mapper queries for structure) then Surgeon (targeted edits). |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write wiki pages and execute remote commands. |
| **Git** | Distributed version control system; every wiki page edit is a commit, giving full history and rollback. |
| **slug** | A URL-friendly identifier for a wiki page (e.g., `services/voice-stt-tts.md`). |
| **nologin** | A shell assigned to system accounts that prevents interactive login, used for the `raphael` service user. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted by the mapper. |
| **Config Key Map** | A structured extraction of configuration keys and their locations across a project's files. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:56 AM EST.*
