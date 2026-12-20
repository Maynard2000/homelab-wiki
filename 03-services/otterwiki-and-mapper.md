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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates in several stages:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. New commits produce a list of changed files queued as `pending_files` (capped at 50).

2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests. Each manifest declares `pages` with a `slug`, `title`, `rag_query`, and source `files`. Archived projects (`status: archived`) are skipped.

3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint by health-checking `ORIN_LLM_URL` (agx-orin) then `Z170N_LLM_URL` (z170n). It reads source files (up to 4,500 chars each, redacted via `_exec.redact_text`), queries the RAG service at `RAG_URL/search` for context, and synthesizes a wiki page.

4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits it as `Raphael: update <page>`. The tool enforces linting (`lint_markdown`, `lint_wiki_path`) before any write.

5. **Glossary & Cross-Links** — After publishing, `_wiki_glossary` rebuilds the glossary and `linkify_markdown` injects cross-reference anchors across pages.

The curation loop respects a `MAX_CYCLES_PER_COMMIT` of 2 and pauses when the user is active (`is_user_busy` checks for in-flight web tasks or recent activity within 20 seconds).

### Raphael Mapper — Parsers & Contract Maps

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It exposes a FastAPI endpoint on port `8003` with these parser modules:

| Parser | Module | Extracts |
|--------|--------|----------|
| Python | `parsers/py_parser.py` (stdlib `ast`) | Imports, classes, functions, call graphs |
| Web Contracts | Contract map builder | API routes, request/response shapes |
| Config Keys | Config key map builder | Key-value config structures |

The mapper is **stateless**—each request parses the target repo on the fly and returns structured JSON. No database or persistent cache is involved.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

The mapper playbook provisions the `/opt/raphael-mapper` directory, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.

### Systemd Units

Both services use standard systemd units:

- **`otterwiki.service`** — starts on boot (`enabled`), listens on `8080`.
- **`raphael-mapper.service`** — starts on boot (`enabled`), listens on `8003`, runs as user `raphael`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

OtterWiki is reachable at `http://wiki.home` via the homelab DNS. The mapper is accessed internally by Raphael's tool chain at `orin-nano:8003`.

### SSH Publishing Path

`wiki_write` connects to `orin-nano` using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. The remote command sequence is:

1. `mkdir -p` the target directory inside `WIKI_REPO`
2. Decode base64 content and write the `.md` file
3. `git add` and `git commit` with author `Raphael <raphael@homelab.local>`

The entire operation has a 15-second timeout.

### State & Caching

Curation state is persisted at `~/.cache/raphael_wiki_state.json`. It tracks `pending_files`, `repo_shas` (last-seen HEAD per repo), `commit_fingerprint`, `cycles_this_commit`, and a `paused` flag. The fingerprint is a SHA-1 hash of all repo HEADs concatenated—when it changes, the cycle counter resets.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `a1b2c3d`) uniquely identifying a point in version history. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt for better accuracy. |
| **LLM** | Large Language Model — the AI model (hosted on agx-orin or z

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:56 PM EST.*
