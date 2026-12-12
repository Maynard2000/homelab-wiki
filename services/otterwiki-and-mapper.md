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

### How Content Gets Written

Raphael writes wiki pages via the **`wiki_write`** tool, which:

1. Lints the page path and Markdown body (minimum 10 chars).
2. Base64-encodes the content and SSHes into the wiki host.
3. Creates directories, writes the file, then runs `git add` + `git commit` as user `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/otterwiki`).

### Automated Curation (`curate_wiki`)

The **`curate_wiki`** tool runs a continuous low-priority loop that:

- **Discovers** new subjects by diffing recent commits in `homelab-iac` and `lab-runner` repos (tracked via SHA cursors in `~/.cache/raphael_wiki_state.json`).
- **Synthesizes** page subjects using LLM calls (prefers `agx-orin`, falls back to `z170n` via health-check).
- **Queries RAG** (`raphael-rag` on port `8002`) for grounding context before writing.
- **Publishes** pages through `wiki_write`, then updates the wiki home page with a timestamped index.
- **Respects user activity** — pauses curation when the user has active tasks or recent interaction (20-second cooldown).

---

## `raphael-mapper` (Port `8003`)

### What It Is

A stateless FastAPI microservice on `agx-orin` (`192.168.1.116`) that parses source repositories on the fly into structured representations:

- **AST (Abstract Syntax Tree):** Python source parsed via stdlib `ast` module — extracts classes, functions, imports, and call graphs.
- **Web Contract Map:** Identifies API endpoints, request/response shapes, and route definitions.
- **Config Key Map:** Extracts configuration keys and their usage sites across files.

This enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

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

1. **Python** (`parsers/py_parser.py` via stdlib `ast`): Extracts classes, functions, imports, decorators, and module-level assignments.
2. **Web Contract checks:** Identifies HTTP routes and API surface area.
3. **Config Key Map:** Scans for configuration variable references across the codebase.

### How It Fits the Data Flow

```
Raphael (lab-runner)
  → HTTP POST to agx-orin:8003
    → raphael-mapper parses repo files
      → Returns compact AST/contract summary (~1.5k-3k tokens)
        → Raphael uses summary for targeted code edits
```

The mapper is **stateless** — it receives file paths or repo references, parses them, and returns structured JSON. No database, no caching layer. This keeps it simple and restartable.

---

## Co-Located Services on `agx-orin`

From `profile_infra.yaml`, the following services run on the same host:

| Service | Port | Unit | State |
| :--- | :--- | :--- | :--- |
| `raphael-mapper` | `8003` | `raphael-mapper.service` | enabled |
| `otterwiki` | `8080` | `otterwiki.service` | enabled |
| `raphael-router` | `8085` | `raphael-router.service` | enabled |
| `raphael-tts` | `8880` | `raphael-tts.service` | enabled |
| `raphael-stt` | `8001` | — | running |
| `raphael-rag` | `8002` | — | running |
| `qdrant` | `6333` | — | running |
| `nfs-server` | `2049` | — | running |

---

## Recent Changes

Recent commits show active development on both the wiki and mapper ecosystem:

- **`aafa184`**: OtterWiki included in `sync_rag` and Qdrant sync on every commit — wiki content is now indexed for RAG retrieval.
- **`dfe0085`**: Deleted document paths sent during incremental `sync_rag` — stale wiki pages are properly removed from the vector store.
- **`3b90bcc`**: Harness refactored to a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) — affects how wiki curation tasks are orchestrated.
- **`dac8ccd`**: Watchdog hardening with 2-stage stall abort, ticket dedup, and secret redaction — ensures wiki writes don't leak credentials.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:38 AM EST.*
