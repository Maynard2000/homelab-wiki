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

### Service Registration (from `profile_infra.yaml`)

OtterWiki runs as a systemd-managed service on port **8080**:

- **Unit:** `otterwiki.service`
- **Port:** `8080`
- **State:** `enabled`

Other co-located services on the same host:

- **`raphael-mapper.service`** — port `8003`, enabled
- **`raphael-router.service`** — port `8085`, enabled
- **`raphael-tts.service`** — port `8880`, enabled

---

## Wiki Toolchain (`lab-runner/tools/`)

### `wiki_write.py` — Create/Update Pages

The `wiki_write` tool creates or updates Markdown pages by SSHing into the wiki host. The pipeline:

1. **Arg normalization** — `normalize_args()` accepts aliases (`page`/`path`/`slug`/`file`, `content`/`body`/`markdown`/`text`).
2. **Path linting** — `lint_wiki_path()` validates the slug (no spaces; alphanumeric, hyphens, underscores, dots).
3. **Markdown linting** — `lint_markdown()` enforces a minimum of 10 characters.
4. **Base64 transport** — Content is base64-encoded to avoid shell-escaping issues over SSH.
5. **Remote execution** — A single SSH command chain: `mkdir -p` → `base64 -d > file` → `git add` → `git commit` (author: `Raphael <raphael@homelab.local>`).
6. **Confirmation** — Returns the published URL (e.g., `http://wiki.home/services/otterwiki`).

### `curate_wiki.py` — Background Curation Engine

A multi-action tool (`status`, `step`, `reorganize`, `pause`, `resume`, `prune`) that continuously keeps the wiki in sync with infrastructure changes:

- **Commit tracking** — Monitors `HEAD` of both `~/homelab-iac` and `~/lab-runner` via `git_changed_files()`, queuing up to 50 pending files.
- **State persistence** — Saves curation state to `~/.cache/raphael_wiki_state.json` (cursor position, pending files, last curated subjects, tracks).
- **User-aware scheduling** — `is_user_busy()` checks active tasks in `web.TASKS` and a 20-second idle window to avoid competing with interactive work.
- **Remote page listing** — SSHes into the wiki host and runs `find . -maxdepth 4 -name '*.md'` to enumerate existing pages.
- **Home page generation** — `_update_home()` rebuilds the wiki index page with a timestamp, mode indicator (Paused/Continuous), and track-based subject grouping.

### `_wiki_planner.py` — LLM-Powered Planning

The planning module synthesizes curation subjects using LLM inference:

- **LLM failover** — `_pick_llm_url()` health-checks `agx-orin` (`192.168.1.116`) first, then falls back to `z170n` (`192.168.1.103`).
- **RAG integration** — `query_rag()` POSTs to `{RAG_URL}/search` with a query and `top_k`, returning matching chunks from the vector store.
- **Tool table generation** — `_tool_table()` AST-parses every `*.py` in `lab-runner/tools/` to extract `TOOL_NAME`, `TOOL_DESC`, and function signatures for auto-documentation.
- **Service discovery** — `_service_subjects()` scans `~/homelab-iac/playbooks/*.y*ml` to identify infrastructure services needing wiki coverage.

---

## Semantic Vector RAG (Planned Upgrade)

The `wiki_search` tool is being upgraded from keyword matching to semantic retrieval:

| Component | Node | Detail |
| :--- | :--- | :--- |
| Embedding model | `z170n` (`192.168.1.103`) | `nomic-embed-text` or `bge-small-en-v1.5` via `llama-server` |
| Vector store | `sandbox` (`192.168.1.99`) | `sqlite-vec` in `/opt/otterwiki/app-data/` |
| Auto-sync hook | Wiki host | Git `post-commit` hook triggers re-indexer |
| Search tool | `agx-orin` (`192.168.1.116`) | `wiki_search.py` embeds query → top 3–5 chunks |

**Data flow:** Page edit → Git commit → post-commit hook → Python re-indexer chunks & embeds via z170n → stores vectors in sandbox sqlite-vec → `wiki_search` embeds user query → cosine similarity returns top matches.

---

## How It All Wires Together

1. **Ansible** (`homelab-iac/playbooks/otterwiki.yml`) deploys the Docker container and systemd unit.
2. **Raphael** writes/updates pages via `wiki_write.py` over SSH → Git commit on the wiki host.
3. **`curate_wiki.py`** detects new commits in IaC/runner repos, plans subjects via LLM, and orchestrates background curation.
4. **`_wiki_planner.py`** queries the RAG endpoint and LLM health endpoints to ground generated content.
5. **Semantic RAG** (once deployed) closes the loop by making all wiki content searchable by concept rather than keyword.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:32 PM EST.*
