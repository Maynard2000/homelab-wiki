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

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml`. It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files.
2. **Project Discovery** — `_discover_project_repos` reads `PROJECT.yaml` manifests to find page slugs, associated source files, and RAG queries. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner.py` picks a healthy LLM endpoint (preferring `agx-orin`, falling back to `z170n`) and generates page content. It also queries the RAG service (`raphael-rag` on port `8002`) for contextual hits.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary and linkifies terms across pages. `_wiki_architect` can optimize taxonomy.

State is persisted to `~/.cache/raphael_wiki_state.json`, tracking pending files, last-curated timestamps, and a commit fingerprint. The curation loop is capped at `MAX_CYCLES_PER_COMMIT = 2` and respects a user-busy lock (`is_user_busy`) to avoid competing with interactive tasks.

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It supports:

- **Python parser** (`parsers/py_parser.py` via stdlib `ast`) — extracts classes, functions, imports, and call graphs.
- **Web Contract Map** — parses route definitions and API contracts.
- **Config Key Map** — extracts configuration keys and their usage sites.

The service is stateless: each request supplies a repo path or URL, and the mapper returns structured JSON summaries.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper systemd user | `raphael` (system, `nologin`) |
| Wiki systemd unit | `otterwiki.service` |
| Mapper systemd unit | `raphael-mapper.service` |

Both units are `enabled` and `running`. OtterWiki listens on `8080`; the mapper listens on `8003`.

### SSH & Wiki Write Path

`wiki_write` connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. The remote command creates parent directories, decodes the base64 payload into the target `.md` file, stages it with `git add`, and commits only if the diff is non-empty. The timeout is 15 seconds.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| `raphael-stt` | `8001` | Speech-to-text |
| `raphael-rag` | `8002` | RAG search API |
| `raphael-mapper` | `8003` | AST & contract mapper |
| `raphael-router` | `8085` | Request router |
| `otterwiki` | `8080` | Git-backed wiki |
| `raphael-tts` | `8880` | Text-to-speech |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and injects them into an LLM prompt to ground responses in real data. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `a1b2c3d`) used to detect which files changed between revisions. |
| **venv** | Python virtual environment — an isolated directory containing a Python interpreter and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and deploy software across servers over SSH. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: *Scout* uses the mapper to gather structured code summaries cheaply; *Surgeon* applies targeted edits based on that intelligence. |
| **Web Contract Map** | A structured summary of HTTP routes, methods, and expected payloads extracted from a codebase. |
| **Config Key Map** | A structured inventory of configuration keys (env vars, YAML keys) and where they are referenced in code. |
| **`PROJECT.yaml`** | A manifest file in a repo that declares project metadata, wiki page slugs, and source files to scan for curation. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`nologin`** | A shell assigned to system accounts that denies interactive login, used here for the `raphael` service user. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:44 PM EST.*
