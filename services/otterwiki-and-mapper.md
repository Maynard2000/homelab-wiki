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
4. **Remote write** — Content is base64-encoded, sent via SSH, decoded on the wiki host, then `git add` + `git commit` under the identity `Raphael <raphael@homelab.local>`.
5. **Error recovery** — Defensive tool JSON/Markdown parsing with a cap of 2 consecutive retries on parse/lint errors.

### `curate_wiki.py` — Automated Curation Daemon

A background worker that continuously inspects OtterWiki against the latest Git commits in `homelab-iac` and `lab-runner`, then curates one subject at a time.

- **State persistence** — JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, cursor position, and curated subjects.
- **Commit tracking** — `_refresh_pending_commits()` diffs `git_head()` against stored SHAs across both repos, collecting up to 50 changed files.
- **User-aware scheduling** — `is_user_busy()` checks active web tasks and a 20-second idle window before yielding.
- **Actions** — `status`, `step`, `reorganize`, `pause`, `resume`, `prune`.
- **Home page auto-update** — `_update_home()` regenerates the wiki index page with timestamps and track-based slug grouping.

### `_wiki_planner.py` — Subject Synthesis & LLM Routing

The planning layer that decides what to curate and how:

- **LLM failover** — `_pick_llm_url()` health-checks `agx-orin` (`192.168.1.116`) first, then falls back to `z170n` (`192.168.1.103`) with a 0.6s timeout.
- **RAG integration** — `query_rag()` POSTs to the RAG endpoint (`RAG_URL/search`) with a query and `top_k`, returning matching Markdown chunks.
- **Tool table generation** — `_tool_table()` AST-parses all `*.py` files in `lab-runner/tools/` to extract `TOOL_NAME`, `TOOL_DESC`, and function signatures for auto-documentation.
- **Service discovery** — `_service_subjects()` scans `~/homelab-iac/playbooks/*.yml` to identify deployable services.

### `_wiki_guard.py` — Shared Linting & SSH Utilities

Centralized module providing:

- `WIKI_REPO` — canonical path constant for the Git repository.
- `lint_wiki_path()` — slug validation.
- `lint_markdown()` — content validation with mobile table enforcement.
- `normalize_args()` — flexible argument alias resolution.
- `run_wiki_ssh()` — SSH execution wrapper with timeout handling.
- `tool_err()` — standardized error response formatting.

---

## Semantic Vector RAG

### Architecture

Search is being upgraded from exact keyword/regex matching to semantic vector retrieval:

| Component | Host | Function |
| :--- | :--- | :--- |
| Embedding model | `z170n` (`192.168.1.103`) | Serves nomic-embed-text or bge-small-en-v1.5 via `llama-server` |
| Vector store | `sandbox` (`192.168.1.99`) | sqlite-vec DB in `/opt/otterwiki/app-data/` |
| Re-indexer | wiki host | Git post-commit hook triggers Python re-indexer |

### Data Flow

1. Page edited via OtterWiki UI or `wiki_write` → Git commit.
2. Post-commit hook fires → Python re-indexer chunks Markdown and embeds via `z170n`.
3. Embeddings stored in sqlite-vec on `sandbox`.
4. `wiki_search.py` embeds the query via `z170n`, retrieves top 3–5 chunks from `sandbox`.
5. Results returned to Raphael within the 24,576-token context window.

### Deployment

Codified in `Maynard2000/homelab-iac` via Ansible playbooks. The embedding service, indexer script, and Git hook are all managed declaratively.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:28 AM EST.*
