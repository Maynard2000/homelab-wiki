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

The `curate_wiki` tool is the brain behind automated documentation. It operates in several stages:

1. **Commit Detection** — `_refresh_pending_commits()` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. New commits produce a list of changed files queued as `pending_files` (capped at 50).

2. **Project Discovery** — `_discover_project_repos()` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests. Each manifest can declare `pages` with a `slug`, `title`, `rag_query`, and source `files`. Archived projects (`status: archived`) are skipped.

3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint by health-checking `ORIN_LLM_URL` (agx-orin) then `Z170N_LLM_URL` (z170n). It reads source files (up to 4,500 chars each, redacted via `_exec.redact_text`), queries the RAG service at `RAG_URL/search` for context, and synthesizes a wiki page.

4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`. The tool returns a URL like `http://wiki.home/<slug>`.

5. **Glossary & Cross-Links** — After publishing, `_wiki_glossary` rebuilds a glossary page and `linkify_markdown` adds cross-links between pages.

The curation loop respects a `MAX_CYCLES_PER_COMMIT` limit of 2 and pauses when the user is active (`is_user_busy()` checks for in-flight web tasks or recent activity within 20 seconds).

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It supports:

- **Python parser** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — identifies API routes, request/response shapes.
- **Config Key Map** — catalogs configuration keys across files.

The service is stateless: each request parses the target repo on-the-fly and returns structured JSON. No database or persistent cache is required.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper system user | `raphael` (nologin) |
| OtterWiki unit | `otterwiki.service` |
| Mapper unit | `raphael-mapper.service` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The Ansible playbooks in `homelab-iac` handle initial provisioning, dependency installation, and systemd unit file management.

### Port Map (orin-nano)

| Service | Port |
|---------|------|
| OtterWiki | `8080` |
| Raphael Mapper | `8003` |
| Raphael RAG | `8002` |
| Raphael Router | `8085` |

### SSH Publishing Path

`wiki_write` connects via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py` to `WIKI_HOST`. The remote command creates directories, decodes the base64 payload, stages the file, and commits—only if `git diff --cached` shows changes. This idempotent approach prevents empty commits.

### State & Telemetry

Curation state persists in `~/.cache/raphael_wiki_state.json`, tracking `paused`, `pending_files`, `last_curated`, `cursor`, `tracks`, and `repo_shas`. A `commit_fingerprint` (SHA-1 of all repo HEADs) resets the cycle counter when new commits land. Telemetry events are emitted via `telemetry_events.emit_telemetry_event` for observability.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and feeds them to an LLM as context. |
| **LLM** | Large Language Model — the AI model (e.g., running on agx-orin or z170n) that synthesizes wiki content from source files and RAG hits. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `abc1234`) used to detect new changes since the last scan. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for a compact structural summary; "Surgeon" applies targeted edits based on that summary. |
| **Web Contract Map** | A structured summary of an API's routes, methods, and expected request/response shapes. |
| **Config Key Map** | A catalog of all configuration keys found across a project's files, useful for auditing and refactoring. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:26 PM EST.*
