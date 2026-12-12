# Service Deep-Dive: OtterWiki & AST Repo Mapper

## Overview

Two services power the homelab's knowledge and code-intelligence layers. **OtterWiki** is the living documentation hub at `http://wiki.home` — a Dockerized Markdown wiki backed by Git. **`raphael-mapper`** is a stateless FastAPI microservice that parses source repositories into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map, enabling token-efficient code inspection (~1.5k–3k tokens instead of full-file reads).

---

## Node Inventory

| Node (`IP`) | Role |
| :--- | :--- |
| `wiki host` (`WIKI_HOST`) | OtterWiki container |
| `agx-orin` (`192.168.1.116`) | LLM inference, mapper host |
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

### Service Registration

OtterWiki runs as a systemd-managed service on port **8080**:

- **Unit:** `otterwiki.service`
- **Port:** `8080`
- **State:** `enabled`

Other co-located services on the same host:

- **`raphael-mapper.service`** — port `8003`, enabled
- **`raphael-router.service`** — port `8085`, enabled
- **`raphael-tts.service`** — port `8880`, enabled

### How Raphael Writes to OtterWiki

The `wiki_write` tool publishes pages via SSH. The data flow:

1. **Input** — `page` (relative path) and `content` (Markdown text) are validated and linted.
2. **Base64 encode** — Content is base64-encoded to survive shell escaping.
3. **Remote SSH command** — A single shell pipeline runs on the wiki host:
   - `mkdir -p` ensures the directory exists.
   - `base64 -d` decodes and writes the `.md` file.
   - `git add` + `git commit` (author: `Raphael <raphael@homelab.local>`) commits the change.
4. **Result** — The page is live at `http://wiki.home/<path>` (minus `.md` suffix).

### Automated Curation (`curate_wiki`)

The `curate_wiki` tool runs a continuous low-priority loop that:

- **Discovers** new subjects by diffing Git HEADs in `homelab-iac` and `lab-runner` repos (tracked via `_wiki_planner.py`).
- **Queries RAG** (`raphael-rag` on port `8002`) for relevant context snippets.
- **Synthesizes** wiki pages using an LLM (picked between `agx-orin` and `z170n` based on health checks).
- **Publishes** via `wiki_write`, then updates the wiki home page with a timestamped index.
- **Respects user activity** — pauses curation when the user has active tasks (`is_user_busy()` checks `web.TASKS`).

State is persisted to `~/.cache/raphael_wiki_state.json` (tracks pending files, last curated subjects, cursor position, and pause flag).

---

## `raphael-mapper` (AST Repo Mapper)

### What It Is

A stateless FastAPI microservice that parses source code on the fly. Instead of reading entire files (which burns tokens), Raphael's **Scout & Surgeon** pipeline calls the mapper to get a compact structural summary: ~1.5k–3k tokens for a multi-file project.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Target Host** | `agx-orin` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Supported Parsers

1. **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts classes, functions, imports, and decorators into a structured AST summary.
2. **Web Contract Map** — identifies API endpoints, routes, and HTTP method contracts.
3. **Config Key Map** — extracts configuration keys and their locations across files.

### How It Fits the Pipeline

When Raphael needs to understand or edit code:

1. **Scout phase** — Calls `raphael-mapper` to get a structural map of the target repo.
2. **Surgeon phase** — Uses the compact AST summary to plan edits, then reads only the specific files/lines needed.

This two-phase approach avoids flooding the LLM context window with full source files.

---

## How They Wire Together

```
User / Raphael Agent
        │
        ├── wiki_write ──SSH──▶ OtterWiki (port 8080)
        │                           └── Git repo (auto-commit)
        │
        ├── curate_wiki
        │       ├── _wiki_planner ──▶ RAG search (port 8002)
        │       │       └── queries Qdrant (port 6333)
        │       ├── LLM (agx-orin or z170n)
        │       └── wiki_write ──▶ OtterWiki
        │
        └── Scout & Surgeon ──▶ raphael-mapper (port 8003)
                                    └── AST / Contract / Config maps
```

Recent commits show OtterWiki is now included in `sync_rag` and Qdrant sync on every commit, meaning wiki content is continuously indexed for retrieval.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
| :--- | :--- | :--- |
| **AST** | Abstract Syntax Tree | The core data structure `raphael-mapper` produces — a tree representation of source code that lets Raphael inspect code structure without reading full files. |
| **RAG** | Retrieval-Augmented Generation | `curate_wiki` queries the RAG service (port `8002`) to pull relevant context before synthesizing wiki pages, grounding content in real infrastructure data. |
| **SSH** | Secure Shell | The transport protocol `wiki_write` uses to remotely write files and run Git commands on the wiki host. |
| **API** | Application Programming Interface | `raphael-mapper` exposes its parsers as HTTP API endpoints consumed by the Scout & Surgeon pipeline. |
| **LLM** | Large Language Model | Used by `curate_wiki` to synthesize wiki content; health-checked across `agx-orin` and `z170n

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:57 PM EST.*
