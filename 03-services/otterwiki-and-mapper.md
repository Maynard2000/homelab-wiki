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

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. New commits produce a list of changed files queued as `pending_files` (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests. Each manifest can declare `pages` with a `slug`, `title`, `rag_query`, and source `files`. Archived projects (`status: archived`) are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks a healthy LLM endpoint (preferring `agx-orin`, falling back to `z170n`) and queries the RAG service (`raphael-rag` on port `8002`) for context. Source files are read via `read_safe` (redacted, truncated at 4 500 chars).
4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`. The tool returns the public URL (e.g., `http://wiki.home/services/voice-stt-tts`).
5. **Glossary & Cross-Links** — After each cycle, `_wiki_glossary` rebuilds the glossary and `linkify_markdown` inserts cross-reference anchors across pages.

A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from running while the user is actively chatting or a task is in flight.

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` installs into `/opt/raphael-mapper` with an isolated Python `venv`. It runs under the unprivileged system user `raphael` (shell: `nologin`). Supported parsers include:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — parses route definitions and API contracts.
- **Config Key Map** — extracts configuration keys and their usage sites.

The service is stateless: each request supplies a repo path or payload, and the mapper returns structured JSON summaries. No database or persistent storage is required.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper systemd user | `raphael` (`nologin`) |
| Wiki systemd unit | `otterwiki.service` |
| Mapper systemd unit | `raphael-mapper.service` |

Both units are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The Ansible playbook `deploy_mapper.yml` handles venv creation, file sync, and unit registration for the mapper. OtterWiki is provisioned separately within `homelab-iac`.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki HTTP |
| Raphael Mapper | `8003` | AST / contract API |
| Raphael RAG | `8002` | Vector search |
| Raphael Router | `8085` | Task routing |

### SSH Publishing Path

`wiki_write` connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. The remote command creates the target directory, decodes the base64 payload, stages the file, and commits—only if `git diff --cached` shows changes. This idempotent approach avoids empty commits.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a structured, tree-shaped representation of source code that preserves imports, classes, functions, and their relationships without needing to read raw text. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt to ground its answers in real data. |
| **LLM** | Large Language Model — the AI model (e.g., running on `agx-orin` or `z170n`) that synthesizes wiki content from source files and RAG context. |
| **venv** | Python virtual environment — an isolated directory containing a Python interpreter and packages, preventing dependency conflicts between projects. |
| **systemd** | The init system and service manager on Linux; `.service` units define how a program starts, stops, and restarts. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across servers. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: *Scout* uses the mapper to cheaply survey a codebase, then *Surgeon* makes targeted edits based on that structured intelligence. |
| **Web Contract Map** | A structured summary of an application's HTTP routes, methods, and expected request/response shapes. |
| **Config Key Map** | A structured summary of configuration keys (environment variables, settings) and where they are referenced in code. |
| **`PROJECT.yaml`** | A manifest file in a repo that declares its wiki pages, source files, and metadata so `curate_wiki` can auto-discover and document it. |
| **`WIKI_REPO`** | The Git repository path on `

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:53 AM EST.*
