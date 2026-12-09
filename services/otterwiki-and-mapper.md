# Service Deep-Dive: OtterWiki & Wiki Toolchain

## Overview

**OtterWiki** is the homelab's living knowledge base at `http://wiki.home` — a Dockerized Markdown wiki backed by Git. A suite of Python tools in `lab-runner/tools/` gives Raphael full programmatic control: writing pages, reading content, curating taxonomy, and searching via semantic vector RAG. All infrastructure is codified in `~/homelab-iac` via Ansible.

---

## Node Inventory

| Node | Role |
| :--- | :--- |
| `wiki host` (`WIKI_HOST`) | OtterWiki container |
| `orin-nano` (`192.168.1.116`) | LLM inference (primary) |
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
4. **Remote write** — Content is base64-encoded, piped over SSH, written to `WIKI_REPO/<page>`, then committed as user `Raphael <raphael@homelab.local>`.

All linting, error recovery, and SSH helpers are centralized in `_wiki_guard.py`.

### `curate_wiki.py` — Automated Knowledge Curation

A background daemon that continuously syncs wiki content with Git changes:

- **State tracking** — Persists to `~/.cache/raphael_wiki_state.json` (pending files, cursor position, paused flag, tracks).
- **Commit diffing** — `_refresh_pending_commits()` compares `git_head()` of both `homelab-iac` and `lab-runner` against stored SHAs, collecting up to 50 changed files.
- **User-aware scheduling** — `is_user_busy()` checks active web tasks and a 20-second idle window before running.
- **Actions** — `status`, `step`, `reorganize`, `pause`, `resume`, `prune`.
- **Home page** — Auto-generates the wiki homepage with timestamp, mode indicator, and track-based taxonomy.

### `_wiki_planner.py` — LLM-Driven Planning

The planning engine that drives curation decisions:

- **LLM failover** — `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) then `Z170N_LLM_URL` (z170n), selecting the first responsive endpoint.
- **RAG queries** — `query_rag()` POSTs to `RAG_URL/search` with a query and `top_k`, returning matching chunks.
- **Tool introspection** — `_tool_table()` AST-parses all `lab-runner/tools/*.py` files to extract `TOOL_NAME`, `TOOL_DESC`, and `run()` signatures.
- **Service discovery** — `_service_subjects()` scans `homelab-iac/playbooks/*.yml` to map Ansible playbooks to wiki subjects.

---

## Semantic Vector RAG (Planned Upgrade)

The `wiki_search` tool is being upgraded from keyword matching to semantic retrieval:

| Component | Host | Function |
| :--- | :--- | :--- |
| Embedding model | `z170n` (`192.168.1.103`) | Serve nomic-embed-text via llama-server |
| Vector store | `sandbox` (`192.168.1.99`) | sqlite-vec DB in `/opt/otterwiki/app-data/` |
| Re-indexer | wiki host | Git post-commit hook triggers Python indexer |

**Data flow:** Page edit → Git commit → post-commit hook → chunk & embed via z170n → upsert into sqlite-vec on sandbox → `wiki_search` embeds query, returns top 3–5 chunks.

---

## How It All Wires Together

1. **Ansible** (`homelab-iac/playbooks/otterwiki.yml`) deploys the OtterWiki container and bind-mounts `/opt/otterwiki/app-data/`.
2. **Raphael's tools** SSH into the wiki host, write/read Markdown files in the Git repo, and commit changes.
3. **`curate_wiki`** daemon watches Git diffs across `homelab-iac` and `lab-runner`, synthesizes subjects via LLM (orin-nano or z170n), and publishes curated pages.
4. **RAG layer** (planned) closes the loop by indexing all wiki content into embeddings for semantic search, keeping Raphael's context window lean.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:21 AM EST.*
