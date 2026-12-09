# Service Deep-Dive: OtterWiki & Wiki Toolchain

## Overview

**OtterWiki** is the homelab's living knowledge base at `http://wiki.home` — a Dockerized Markdown wiki backed by Git. A suite of Python tools in `lab-runner/tools/` gives Raphael full programmatic control: writing pages, reading content, curating taxonomy, and searching via semantic vector RAG. All infrastructure is codified in `~/homelab-iac` via Ansible.

---

## Node Inventory

| Node | Role |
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
3. **Markdown linting** — `lint_markdown()` enforces a minimum of 10 characters and applies a max 4-column mobile table linter (enforced via `_wiki_guard`).
4. **Remote write** — Content is base64-encoded, sent via SSH, decoded on the wiki host, then committed to Git as user `Raphael <raphael@homelab.local>`.

### `curate_wiki.py` — Automated Curation Daemon

A background worker that inspects OtterWiki against newest Git commits and RAG results, curating one subject at a time. Key behaviors:

- **State tracking** — Persists to `~/.cache/raphael_wiki_state.json` (tracks pending files, cursor position, paused state).
- **Commit diffing** — `_refresh_pending_commits()` compares `homelab-iac` and `lab-runner` HEAD SHAs against stored state to detect new/changed files.
- **User-aware scheduling** — `is_user_busy()` checks active web tasks and a 20-second idle window before yielding.
- **Actions** — `status`, `step`, `reorganize`, `pause`, `resume`, `prune`.
- **Home page auto-update** — `_update_home()` regenerates the wiki index page with timestamps and track-based taxonomy.

### `_wiki_planner.py` — LLM-Driven Planning

The planner synthesizes curation subjects by:

- **LLM failover** — `_pick_llm_url()` health-checks `agx-orin` (`192.168.1.116`) then `z170n` (`192.168.1.103`), selecting whichever responds first.
- **RAG queries** — `query_rag()` POSTs to `{RAG_URL}/search` for top-k semantic hits.
- **Tool introspection** — `_tool_table()` AST-parses all `*.py` files in `lab-runner/tools/` to auto-generate a tool inventory table.
- **Git diffing** — `git_changed_files()` returns files modified since a given SHA across both repos.

### `_wiki_guard.py` — Shared Validation Layer

Centralizes path/markdown linting, error recovery, and defensive tool JSON/Markdown parsing. All wiki tools import from this module (`WIKI_REPO`, `lint_markdown`, `lint_wiki_path`, `normalize_args`, `run_wiki_ssh`, `tool_err`).

---

## Semantic Vector RAG

### Architecture

| Component | Host | Function |
| :--- | :--- | :--- |
| Embedding model | `z170n` (`192.168.1.103`) | Serves nomic-embed-text or bge-small-en-v1.5 via `llama-server` |
| Vector store | `sandbox` (`192.168.1.99`) | sqlite-vec DB in `/opt/otterwiki/app-data/` |
| Re-indexer | wiki host | Git post-commit hook triggers Python re-indexer |

### Data Flow

1. A page is written via `wiki_write` or the OtterWiki UI.
2. Git post-commit hook fires in `/opt/otterwiki/app-data/repository`.
3. Python re-indexer chunks the Markdown, embeds via `z170n`, and upserts into the sqlite-vec store on `sandbox`.
4. `wiki_search` embeds the query via `z170n` and returns top 3–5 matching chunks from `sandbox`.

---

## Deployment & Wiring

- **Ansible** (`~/homelab-iac/playbooks/`) codifies OtterWiki, embedding service, indexer script, and Git hook.
- **SSH** — All wiki tools connect to `WIKI_HOST` using `SSH_KEY_PATH` and `SSH_USER` from `config.py`.
- **LLM endpoints** — `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) are configured in `config.py`; the planner health-checks both with a 0.6s timeout.
- **RAG endpoint** — `RAG_URL` points to the search API on `sandbox`; queried via `POST /search` with `{"query": ..., "top_k": ...}`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:34 AM EST.*
