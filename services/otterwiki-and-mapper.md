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
3. **Markdown linting** — `lint_markdown()` enforces a minimum of 10 characters.
4. **Base64 transport** — Content is base64-encoded to avoid shell-escaping issues.
5. **Remote execution** — `run_wiki_ssh()` executes a compound command: `mkdir -p`, write file, `git add`, `git commit` (author: `Raphael <raphael@homelab.local>`).
6. **Return** — Confirms with the published URL path.

### `curate_wiki.py` — Background Curation Engine

A stateful background worker that keeps the wiki in sync with infrastructure changes:

- **State file:** `~/.cache/raphael_wiki_state.json` — tracks `iac_sha`, `runner_sha`, `pending_files`, `last_curated`, `cursor`, `tracks`, and `paused` flag.
- **Actions:** `status`, `step`, `reorganize`, `pause`, `resume`, `prune`.
- **Commit tracking:** `_refresh_pending_commits()` diffs `homelab-iac` and `lab-runner` HEAD against stored SHAs, collecting up to 50 changed files.
- **User-awareness:** `is_user_busy()` checks active tasks in `web.TASKS` and a 20-second idle window before yielding.
- **Home page generation:** `_update_home()` auto-generates the wiki index page with timestamp, mode (Paused/Continuous), and track-based subject grouping.
- **Remote page listing:** `_list_remote_pages()` SSHes to the wiki host and enumerates all `.md` files up to depth 4.

### `_wiki_planner.py` — LLM-Driven Planning

The planning module that drives curation decisions:

- **LLM selection:** `_pick_llm_url()` health-checks `agx-orin` (`192.168.1.116`) then `z170n` (`192.168.1.103`), falling back to agx-orin.
- **RAG queries:** `query_rag()` POSTs to `RAG_URL/search` with `{query, top_k}` and returns formatted hits.
- **Tool table generation:** `_tool_table()` AST-parses all `lab-runner/tools/*.py` files to extract `TOOL_NAME`, `TOOL_DESC`, and `run()` signatures into a Markdown table.
- **Service subjects:** `_service_subjects()` scans `homelab-iac/playbooks/*.y*ml` to identify deployable services.

---

## Semantic Vector RAG Integration

The wiki search pipeline is being upgraded from keyword matching to semantic retrieval:

| Component | Node | Detail |
| :--- | :--- | :--- |
| Embedding model | `z170n` (`192.168.1.103`) | nomic-embed-text or bge-small-en-v1.5 via `llama-server` |
| Vector store | `sandbox` (`192.168.1.99`) | sqlite-vec in `/opt/otterwiki/app-data/` |
| Re-index trigger | wiki host | Git post-commit hook on repo |
| Query tool | `agx-orin` (`192.168.1.116`) | `wiki_search.py` embeds query, returns top 3–5 chunks |

---

## Service Ports (from `profile_infra.yaml`)

| Service | Port | Systemd Unit |
| :--- | :--- | :--- |
| raphael-mapper | 8003 | `raphael-mapper.service` |
| otterwiki | 8080 | `otterwiki.service` |
| raphael-router | 8085 | `raphael-router.service` |
| raphael-tts | 8880 | `raphael-tts.service` |

---

## Data Flow Summary

1. **Write path:** Raphael calls `wiki_write` → SSH to wiki host → file written + git committed in `/opt/otterwiki/app-data/repository`.
2. **Index path:** Post-commit hook triggers Python re-indexer → chunks embedded via z170n → stored in sqlite-vec on sandbox.
3. **Search path:** `wiki_search` → embed query via z170n → vector similarity search on sandbox → return top-k Markdown chunks.
4. **Curation path:** `curate_wiki` detects new commits in `homelab-iac`/`lab-runner` → `_wiki_planner` uses LLM + RAG to generate/update wiki pages → `wiki_write` publishes them.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:26 AM EST.*
