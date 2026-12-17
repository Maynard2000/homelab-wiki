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

The `curate_wiki` tool is the automation engine behind the wiki. It operates as a background daemon with the following key behaviors:

- **Commit scanning:** Tracks `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` (home dir and `~/projects`) that contains a `PROJECT.yaml`. It records each repo's HEAD SHA and diffs against the last known SHA to find changed files.
- **Pending queue:** Changed files are merged into a `pending_files` list (capped at 50). A commit fingerprint (SHA-1 of all HEADs) resets the cycle counter so each new commit gets up to `MAX_CYCLES_PER_COMMIT` (2) curation passes.
- **LLM selection:** `_wiki_planner.py` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints and picks whichever is alive, falling back to `agx-orin`.
- **RAG enrichment:** Before synthesis, `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) to pull relevant context chunks.
- **Publishing:** `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **State persistence:** All cursor positions, pending files, and curated history are stored in `~/.cache/raphael_wiki_state.json`.
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid curation during interactive sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is intentionally stateless—it receives a repo path or file content, parses it, and returns structured JSON. No database, no caching layer.

## Deployment & Wiring

### Ansible & Systemd

Both services are deployed from `homelab-iac`:

- **Raphael Mapper:** `~/homelab-iac/deploy_mapper.yml` provisions the `/opt/raphael-mapper` directory, creates the `raphael` system user, installs the Python venv, and enables `raphael-mapper.service`.
- **OtterWiki:** Deployed via its own Ansible role; the `otterwiki.service` unit manages the process on port `8080`.

### Port Map (orin-nano)

| Service | Port | State |
|---------|------|-------|
| `raphael-stt` | `8001` | running |
| `raphael-rag` | `8002` | running |
| `raphael-mapper` | `8003` | running |
| `raphael-router` | `8085` | running |
| `otterwiki` | `8080` | running |
| `raphael-tts` | `8880` | enabled |

### Wiki Write Flow

1. `curate_wiki` calls `wiki_write(page, content)`.
2. `lint_wiki_path` validates the slug (no spaces, `.md` extension).
3. `lint_markdown` enforces a minimum of 10 characters.
4. Content is base64-encoded, sent via `run_wiki_ssh` with a 15-second timeout.
5. Remote command: `mkdir -p` → decode → `git add` → `git commit`.
6. Returns the public URL: `http://wiki.home/<slug>`.

### Project Discovery via PROJECT.yaml

Any repo under `SCAN_ROOTS` with a `PROJECT.yaml` is auto-discovered. The manifest declares:

- `project` / `status` (active or archived)
- `domain` (default `04-projects`)
- `pages` list with `slug`, `title`, `files`, and optional `rag_query`

This lets new projects self-register into the wiki curation pipeline without manual configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate an answer, grounding output in real data. |
| **LLM** | Large Language Model — the AI model (e.g., running on `agx-orin` or `z170n`) that synthesizes wiki content from source files and RAG context. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **SSH** | Secure Shell — encrypted remote-login protocol used here to write wiki files and run Git commands on `orin-nano`. |
| **HEAD** | In Git, the pointer to the latest commit on the current branch; used to detect new changes. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: "Scout" uses the mapper for lightweight structural summaries, "Surgeon" applies targeted edits. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured inventory of configuration keys and their values/defaults extracted from

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:06 PM EST.*
