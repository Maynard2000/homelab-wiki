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

Both units are set to `enabled` (start on boot) and confirmed `running` in the `profile_infra.yaml` detected-services list.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates a multi-stage pipeline:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` (`~/` and `~/projects`), reads each `PROJECT.yaml`, and extracts page slugs, titles, RAG queries, and source file lists. Archived projects are skipped.
3. **LLM Synthesis** — `_pick_llm_url` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), selecting the first responsive endpoint. Source files are read via `read_safe` (redacted, capped at 4,500 chars) and enriched with RAG hits from `raphael-rag` (`/search`, top-k 5).
4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks paused status, pending files, last-curated timestamps, repo SHAs, and a commit fingerprint. A `_WORK_LOCK` and `is_user_busy()` check prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless: each request supplies a repo path or file content, and the service returns structured JSON summaries. It supports Python parsing through the standard library `ast` module, with additional parsers for other languages.

## Deployment & Wiring

### Ansible & Systemd

Both services are deployed from `homelab-iac`:

- **`otterwiki.service`** — runs the OtterWiki application on port `8080`.
- **`raphael-mapper.service`** — deployed via `~/homelab-iac/deploy_mapper.yml`. Installs the FastAPI app into `/opt/raphael-mapper`, creates the `raphael` system user, and configures the systemd unit to listen on port `8003`.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki UI & Git backend |
| Raphael Mapper | `8003` | AST / contract parsing |
| Raphael RAG | `8002` | Vector search (used by curation) |
| Raphael Router | `8085` | Request routing |

### Wiki Write Flow

The `wiki_write` tool accepts `page` (relative path) and `content` (Markdown). It validates the path via `lint_wiki_path`, lints the body via `lint_markdown` (minimum 10 chars), base64-encodes the content, and executes a remote SSH command that creates directories, writes the file, stages it, and commits if the diff is non-empty. The tool returns a confirmation with the published URL.

### Curation Cycle Limits

`MAX_CYCLES_PER_COMMIT` is set to `2`, meaning each unique commit fingerprint triggers at most two curation passes before the tool waits for new changes. This prevents runaway LLM usage on rapid-fire commits.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used for programmatic analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks (`.yml`) describe desired server state. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate an answer, improving accuracy. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: *Scout* uses the mapper to gather structural context cheaply; *Surgeon* applies targeted edits. |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults extracted from source code. |
| **commit fingerprint** | A SHA-1 hash of all repo HEAD SHAs concatenated together; used to detect when new commits arrive and reset curation counters. |
| **`PROJECT.yaml`** | A manifest file in a project directory declaring its wiki pages, source files, RAG queries, and domain—enabling automatic wiki curation. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages; every write is a Git commit. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:38 AM EST.*
