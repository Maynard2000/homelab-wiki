# Service Deep-Dive: OtterWiki & Wiki Toolchain

## Overview

**OtterWiki** is the homelab's living knowledge base at `http://wiki.home` — a Dockerized Markdown wiki backed by Git. A suite of Python tools in `lab-runner/tools/` gives Raphael full programmatic control: writing pages, reading content, curating taxonomy, and searching via semantic vector RAG. All infrastructure is codified in `~/homelab-iac` via Ansible.

---

## Node Inventory

| Node (`IP`) | Role |
| :--- | :--- |
| `wiki host` (`WIKI_HOST`) | OtterWiki container |
| `agx-orin` (`192.168.1.116`) | LLM inference (primary) |
| `z170n` (`192.168.1.103`) | Embedding model serving |
| `sandbox` (`192.168.1.99`) | Vector store & indexer |

---

## OtterWiki (`http://wiki.home`)

### What It Is

A Dockerized Markdown wiki serving as the homelab's documentation layer. Content lives as `.md` files in a Git-backed repository at `/opt/otterwiki/app-data/repository` on the host, with a SQLite database for metadata.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Ansible Playbook** | `~/homelab-iac/playbooks/otterwiki.yml` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Data directory** | `/opt/otterwiki/app-data/` (bind-mounted) |
| **Git repo path** | `/opt/otterwiki/app-data/repository` |
| **Permissions** | Group `2775` (setgid) on app-data |

---

## Wiki Toolchain (`lab-runner/tools/`)

### `wiki_write.py` — Create/Update Pages

The `wiki_write` tool creates or updates Markdown pages by SSHing into the wiki host. The pipeline:

1. **Arg normalization** — `normalize_args()` accepts aliases (`page`/`path`/`slug`/`file`, `content`/`body`/`markdown`/`text`).
2. **Path linting** — `lint_wiki_path()` validates the slug (no spaces; alphanumeric, hyphens, underscores, dots).
3. **Markdown linting** — `lint_markdown()` enforces a minimum of 10 characters and runs the `_wiki_guard` linter (including the max 4-column mobile table rule).
4. **Remote write** — Content is base64-encoded, piped over SSH, written to `WIKI_REPO/<page>`, then `git add` + `git commit` with author `Raphael <raphael@homelab.local>`.

### `curate_wiki.py` — Automated Curation Engine

A background daemon that continuously inspects new Git commits across `homelab-iac` and `lab-runner`, then auto-generates or updates wiki pages. Key mechanics:

- **State tracking** — Persists to `~/.cache/raphael_wiki_state.json` (pending files, cursor position, paused flag, last curated subjects).
- **Commit diffing** — `_refresh_pending_commits()` calls `git_changed_files()` on both repos since the last known SHA, merging up to 50 pending files.
- **User-aware scheduling** — `is_user_busy()` checks active web tasks and a 20-second idle window; curation pauses when Raphael is actively working.
- **Actions** — `status`, `step`, `reorganize`, `pause`, `resume`, `prune`.
- **Home page** — Auto-updates the wiki index with a timestamped header showing mode (Paused / Continuous Low-Priority Learner) and organized tracks.

### `_wiki_planner.py` — LLM-Assisted Planning

The planning module that drives `curate_wiki`:

- **LLM selection** — `_pick_llm_url()` health-checks `agx-orin` (`192.168.1.116`) then `z170n` (`192.168.1.103`), falling back to agx-orin.
- **RAG queries** — `query_rag()` POSTs to `RAG_URL/search` for top-k context retrieval.
- **Tool table generation** — `_tool_table()` AST-parses all `*.py` files in `lab-runner/tools/` to extract `TOOL_NAME`, `TOOL_DESC`, and function signatures.
- **Service discovery** — `_service_subjects()` scans `~/homelab-iac/playbooks/` for Ansible playbooks to identify deployable services.

### `_wiki_guard.py` — Shared Linting & SSH

Centralized module imported by `wiki_write`, `wiki_read`, and others:

- `WIKI_REPO` — canonical path constant for the Git repository.
- `lint_wiki_path()` — slug validation.
- `lint_markdown()` — content validation including the 4-column mobile table linter (commit `c1c32d0`).
- `run_wiki_ssh()` — SSH execution wrapper with timeout.
- `normalize_args()` — flexible argument alias resolution.

---

## Semantic Vector RAG

### Architecture

Search is being upgraded from keyword/regex matching to semantic vector retrieval:

| Component | Node | Detail |
| :--- | :--- | :--- |
| **Embeddings** | `z170n` (`192.168.1.103`) | nomic-embed-text or bge-small-en-v1.5 via `llama-server` |
| **Vector store** | `sandbox` (`192.168.1.99`) | sqlite-vec in `/opt/otterwiki/app-data/` |
| **Search tool** | `agx-orin` (`192.168.1.116`) | `wiki_search.py` embeds query, returns top 3–5 chunks |

### Data Flow

1. A Git **post-commit hook** in `/opt/otterwiki/app-data/repository` triggers a Python re-indexer whenever pages change (via UI or `wiki_write`).
2. The indexer chunks Markdown, embeds via z170n, and upserts into the sqlite-vec database on sandbox.
3. `wiki_search.py` embeds the user query via z170n, queries sandbox, and returns ranked chunks — keeping results within the 24,576-token context window.

### Deployment

All RAG components (embedding service, indexer script, Git hook) are codified in `Maynard2000/homelab-iac` via Ansible playbooks.

---

## Recent Changes

- **Mobile table linter** (`c1c32d0`) — `_wiki_guard` now enforces a max 4-column table rule to keep pages mobile-friendly.
- **Centralized linting** (`5c1e1ca`) — Path/markdown linting and error recovery consolidated into `_wiki_guard`.
- **Tool parse error cap** (`44e802c`) — Harness caps consecutive tool parse/lint errors at 2 retries before escalating.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:14 PM EST.*
