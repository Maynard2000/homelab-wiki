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
3. **Markdown linting** — `lint_markdown()` enforces a minimum of 10 characters and validates structure.
4. **Remote write** — Content is base64-encoded, piped over SSH, decoded on the wiki host, then `git add` + `git commit` as user `Raphael <raphael@homelab.local>`.

All shared utilities (`WIKI_REPO`, `lint_markdown`, `lint_wiki_path`, `normalize_args`, `run_wiki_ssh`, `tool_err`) are centralized in `_wiki_guard.py`.

### `curate_wiki.py` — Automated Wiki Curation

A background daemon that continuously inspects new Git commits in `homelab-iac` and `lab-runner`, then curates wiki pages for changed subjects. Key behaviors:

- **State tracking** — Persists to `~/.cache/raphael_wiki_state.json` (pending files, cursor position, paused flag, tracks).
- **Commit diffing** — `_refresh_pending_commits()` compares `git_head()` against stored SHAs to find changed files across both repos.
- **User-awareness** — `is_user_busy()` checks active web tasks and recent user activity (20-second window) to avoid competing for resources.
- **Actions** — Supports `status`, `step`, `reorganize`, `pause`, `resume`, `prune`.
- **Home page generation** — `_update_home()` auto-generates the wiki index page with timestamps and track organization.

### `_wiki_planner.py` — Subject Synthesis & LLM Planning

The planning layer that determines what wiki pages need curation:

- **LLM selection** — `_pick_llm_url()` health-checks `agx-orin` (`192.168.1.116`) and `z170n` (`192.168.1.103`), preferring whichever responds first.
- **RAG integration** — `query_rag()` POSTs to `RAG_URL/search` with a query and `top_k`, returning matching chunks from the vector store on `sandbox` (`192.168.1.99`).
- **Tool inventory** — `_tool_table()` AST-parses all `lab-runner/tools/*.py` files to extract `TOOL_NAME`, `TOOL_DESC`, and function signatures.
- **Service discovery** — `_service_subjects()` scans `homelab-iac/playbooks/` for YAML playbooks to identify deployable services.

---

## Semantic Vector RAG

### Architecture

The RAG system enables semantic search over wiki content so Raphael can find relevant runbooks by concept:

- **Embeddings** — Served on `z170n` (`192.168.1.103`) via `llama-server` using a lightweight model (e.g., `nomic-embed-text` or `bge-small-en-v1.5`).
- **Vector Store** — Single-file `sqlite-vec` database on `sandbox` (`192.168.1.99`) inside `/opt/otterwiki/app-data/`. No external database daemons.
- **Auto-Sync** — A Git `post-commit` hook in `/opt/otterwiki/app-data/repository` triggers a Python re-indexer whenever pages are edited via the OtterWiki UI or `wiki_write`.
- **Search API** — `wiki_search.py` embeds the query via `z170n` and returns the top 3–5 matching Markdown chunks from `sandbox`.

### Data Flow

1. Page written via `wiki_write` → SSH to wiki host → Git commit
2. Post-commit hook fires → re-indexer chunks Markdown → embeds via `z170n` → stores in `sqlite-vec` on `sandbox`
3. `wiki_search` query → embed via `z170n` → vector similarity search on `sandbox` → return top chunks

---

## Deployment & Wiring

All services are codified in `~/homelab-iac` via Ansible playbooks. The wiki toolchain runs on `agx-orin` (`192.168.1.116`) as part of the Raphael orchestrator. SSH key authentication connects the toolchain to the wiki host. The `_wiki_guard` module provides defensive error recovery with a cap of 2 consecutive tool parse/lint errors before aborting.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:47 PM EST.*
