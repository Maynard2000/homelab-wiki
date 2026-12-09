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
3. **Markdown linting** — `lint_markdown()` enforces a minimum of 10 characters and applies the max 4-column mobile table linter (enforced via `_wiki_guard`).
4. **Base64 transport** — Content is base64-encoded, sent via SSH, decoded on the remote host, and written to the Git repo.
5. **Git commit** — The remote command runs `git add` and `git commit` with author `Raphael <raphael@homelab.local>`.

All shared utilities (`WIKI_REPO`, `lint_markdown`, `lint_wiki_path`, `normalize_args`, `run_wiki_ssh`, `tool_err`) are centralized in `_wiki_guard.py`.

### `curate_wiki.py` — Background Curation Engine

A background daemon that inspects OtterWiki against newest Git commits and RAG results, curating one subject at a time. Key behaviors:

- **State persistence** — Tracks progress in `~/.cache/raphael_wiki_state.json` (pending files, cursor position, last curated subjects, tracks).
- **Commit diffing** — Uses `_wiki_planner.git_changed_files()` to detect new commits in both `homelab-iac` and `lab-runner` repos since the last known SHA.
- **User-aware scheduling** — `is_user_busy()` checks active web tasks and recent user activity (20-second window) to avoid competing for resources.
- **Actions** — Supports `status`, `step`, `reorganize`, `pause`, `resume`, and `prune`.
- **Home page updates** — Auto-generates the wiki home page with a timestamp, curation mode indicator, and track-based subject listing.

### `_wiki_planner.py` — Planning & LLM Integration

The planning module provides:

- **LLM failover** — `_pick_llm_url()` health-checks `agx-orin` (`192.168.1.116`) first, falling back to `z170n` (`192.168.1.103`).
- **RAG queries** — `query_rag()` POSTs to the RAG endpoint (`RAG_URL/search`) with a query and `top_k`, returning matching Markdown chunks.
- **Tool table generation** — `_tool_table()` AST-parses all `*.py` files in `lab-runner/tools/` to extract `TOOL_NAME`, `TOOL_DESC`, and function signatures.
- **Service subject discovery** — `_service_subjects()` scans `~/homelab-iac/playbooks/` for YAML playbooks to identify deployable services.

---

## Semantic Vector RAG (Planned/In Progress)

The `wiki_search` tool is being upgraded from exact keyword/regex matching to semantic vector retrieval:

| Component | Host | Detail |
| :--- | :--- | :--- |
| Embedding model | `z170n` (`192.168.1.103`) | nomic-embed-text or bge-small-en-v1.5 via `llama-server` |
| Vector store | `sandbox` (`192.168.1.99`) | sqlite-vec in `/opt/otterwiki/app-data/` |
| Auto-sync | Wiki host | Git post-commit hook triggers re-indexer |

The re-indexer chunks Markdown pages, embeds them via `z170n`, and stores vectors in a single-file sqlite-vec database. `wiki_search.py` embeds the query and returns the top 3–5 matching chunks. Deployment is codified in `homelab-iac` via Ansible.

---

## Data Flow Summary

1. **Write path**: Raphael calls `wiki_write` → `_wiki_guard` lints path + markdown → base64 encode → SSH to wiki host → write file → `git commit` → OtterWiki serves updated page.
2. **Curate path**: `curate_wiki` daemon detects new commits → `_wiki_planner` queries RAG + LLM → generates/updates wiki pages via `wiki_write`.
3. **Search path**: `wiki_search` → embed query via `z170n` → query sqlite-vec on `sandbox` → return top-k Markdown chunks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:41 PM EST.*
