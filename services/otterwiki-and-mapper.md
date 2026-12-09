# Service Deep-Dive: OtterWiki & AST Repo Mapper

## Overview

Two complementary services power the homelab's knowledge and code-inspection layers: **OtterWiki** (the human-readable wiki at `http://wiki.home`) and **raphael-mapper** (a stateless AST/Web-Contract microservice on `orin-nano`). Both are deployed via Ansible from `~/homelab-iac` and serve distinct roles — OtterWiki is the documentation layer; raphael-mapper is the code-inspection engine powering Raphael's Scout & Surgeon editing pipeline.

---

## Node Inventory

| Node | Role |
| :--- | :--- |
| `wiki host` (`WIKI_HOST`) | OtterWiki container |
| `orin-nano` (`192.168.1.116`) | raphael-mapper + LLM inference |
| `z170n` (`192.168.1.103`) | Embedding model serving |
| `sandbox` (`192.168.1.99`) | Vector store & indexer |

---

## OtterWiki (`http://wiki.home`)

### What It Is

OtterWiki is a Dockerized Markdown wiki serving as the homelab's living knowledge base. Content lives as `.md` files in a Git-backed repository at `/opt/otterwiki/app-data/repository` on the host, with a SQLite database for metadata.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Ansible Playbook** | `~/homelab-iac/playbooks/otterwiki.yml` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Data directory** | `/opt/otterwiki/app-data/` (bind-mounted) |
| **Git repo path** | `/opt/otterwiki/app-data/repository` |
| **Permissions** | Group `2775` (setgid) on app-data |

### How Raphael Writes to the Wiki

The `wiki_write` tool (`lab-runner/tools/wiki_write.py`) creates or updates Markdown pages by SSHing into the wiki host:

1. **Path sanitization** — `lint_wiki_path()` validates the slug (no spaces; alphanumeric, hyphens, underscores, dots).
2. **Markdown linting** — `lint_markdown()` enforces a minimum of 10 characters and checks structural validity.
3. **Base64 transport** — Content is base64-encoded and piped over SSH, decoded on the remote host, written to the correct subdirectory, then committed to Git with author `Raphael <raphael@homelab.local>`.
4. **Return** — On success, the tool returns the published URL path (e.g., `http://wiki.home/services/otterwiki`).

### Automated Curation (`curate_wiki`)

The `curate_wiki` tool runs a background daemon that:

- **Watches Git commits** in both `homelab-iac` and `lab-runner` repos via `_wiki_planner.py`'s `git_changed_files()`.
- **Queries RAG** (`query_rag()` via `RAG_URL`) for context before curating.
- **Picks an LLM** by health-checking `ORIN_LLM_URL` (`agx-orin`) then falling back to `Z170N_LLM_URL` (`z170n`).
- **Tracks state** in `~/.cache/raphael_wiki_state.json` (pending files, last curated subjects, cursor position).
- **Updates the home page** with a timestamped, auto-curated index of all wiki subjects.
- **Respects user activity** — pauses curation when the user has active tasks (`is_user_busy()` checks `web.TASKS` and a 20-second idle window).

### Semantic Vector RAG (Planned Upgrade)

A planned upgrade will replace exact keyword matching with semantic retrieval:

- **Embeddings** served from `z170n` (`192.168.1.103`) via `llama-server` using a lightweight model (e.g., `nomic-embed-text`).
- **Vector store** on `sandbox` (`192.168.1.99`) using a single-file `sqlite-vec` database inside `/opt/otterwiki/app-data/`.
- **Auto-sync** via a Git post-commit hook in the wiki repository, triggering a Python re-indexer on every page edit.
- **Upgraded `wiki_search.py`** will embed queries via `z170n` and return top 3–5 matching Markdown chunks from `sandbox`.

---

## raphael-mapper (`orin-nano`)

### What It Is

A stateless AST/Web-Contract microservice that parses source code into abstract syntax trees and web-contract descriptors. It powers Raphael's **Scout** (read/analyze) and **Surgeon** (edit/refactor) pipelines by providing structured code intelligence.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Host** | `orin-nano` (`192.168.1.116`) |
| **Role** | AST parsing + LLM inference co-located |
| **LLM endpoint** | `ORIN_LLM_URL` (health-checked at `/health`) |

### How It Integrates

- `_wiki_planner.py` health-checks `ORIN_LLM_URL` first, falling back to `Z170N_LLM_URL` on `z170n` (`192.168.1.103`).
- The planner reads tool source files from `~/lab-runner/tools/`, parses them with Python's `ast` module to extract `TOOL_NAME`, `TOOL_DESC`, and function signatures — building a live tool registry table.
- Service subjects are discovered by scanning `~/homelab-iac/playbooks/*.yml` for deployable services.

---

## Data Flow Summary

```
User / Raphael Agent
  │
  ├─ wiki_write ──SSH──▶ wiki host ──▶ /opt/otterwiki/app-data/repository (Git)
  │                                          │
  │                                    post-commit hook (planned)
  │                                          │
  │                                          ▼
  │                                    sandbox (192.168.1.99)
  │                                    sqlite-vec re-index
  │
  ├─ wiki_search ──▶ z170n (192.168.1.103) embed query
  │                       │
  │                       ▼
  │                  sandbox (192.168.1.99) vector lookup
  │
  └─ curate_wiki ──▶ _wiki_planner.py
                       ├─ git diff (iac + runner repos)
                       ├─ query_rag() ──▶ RAG_URL
                       ├─ health-check LLM (orin-nano → z170n fallback)
                       └─ wiki_write / wiki_read / wiki_manage

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:16 AM EST.*
