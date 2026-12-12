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

Raphael writes wiki pages via the **`wiki_write`** tool. The data flow is:

1. **Input validation** — `lint_wiki_path()` sanitizes the page slug; `lint_markdown()` enforces a minimum of 10 characters.
2. **Base64 encoding** — The Markdown body is base64-encoded to safely traverse SSH.
3. **Remote execution** — An SSH command runs on the wiki host:
   - `mkdir -p` creates any subdirectories.
   - `base64 -d` decodes and writes the `.md` file into the Git repo.
   - `git add` + `git commit` (author: `Raphael <raphael@homelab.local>`) commits the change.
4. **Result** — The page is immediately live at `http://wiki.home/<path>`.

### Automated Curation (`curate_wiki`)

The **`curate_wiki`** tool runs a continuous low-priority loop that:

- **Discovers new subjects** by diffing Git HEADs in `homelab-iac` and `lab-runner` repos (`_refresh_pending_commits`).
- **Queries RAG** (`query_rag` at `RAG_URL/search`) for context on each subject.
- **Picks an LLM** — probes `agx-orin` then `z170n` health endpoints, using whichever responds first.
- **Writes pages** via `wiki_write`, then updates the wiki home page with a timestamped index.
- **Respects user activity** — pauses curation when the user has active tasks (`is_user_busy()`).
- **State persistence** — curation state is saved to `~/.cache/raphael_wiki_state.json` (pending files, last curated slugs, cursor position, paused flag).

---

## `raphael-mapper` (Port `8003`)

### What It Is

A stateless FastAPI microservice that parses source code repositories on the fly. Instead of reading entire files (which can cost 10k+ tokens), Raphael's **Scout & Surgeon** pipeline calls the mapper to get a compact structural summary — typically **1.5k–3k tokens**.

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
2. **Web Contract Map** — identifies API endpoints, request/response shapes, and route definitions.
3. **Config Key Map** — extracts configuration keys and their default values from YAML/INI/env files.

### How It Fits Into the Pipeline

When Raphael needs to understand or edit code:

1. **Scout phase** — calls `raphael-mapper` to get the AST/contract summary of the target file(s).
2. **Surgeon phase** — uses the compact summary to plan precise edits without loading full file contents into the LLM context window.
3. **Result** — dramatically reduced token usage, faster iteration, and fewer context-window overflows.

---

## Co-Located Services on `agx-orin` (`192.168.1.116`)

The `profile_infra.yaml` inventory confirms these services running on the same host:

| Service | Port | Unit | State |
| :--- | :--- | :--- | :--- |
| `raphael-mapper` | `8003` | `raphael-mapper.service` | running |
| `otterwiki` | `8080` | `otterwiki.service` | running |
| `raphael-router` | `8085` | `raphael-router.service` | running |
| `raphael-tts` | `8880` | `raphael-tts.service` | running |

Additional detected services on the network:

- **`nfs-server`** — port `2049`, running
- **`qdrant`** — port `6333`, running (vector store)
- **`raphael-stt`** — port `8001`, running (speech-to-text)
- **`raphael-rag`** — port `8002`, running (RAG search API)

---

## Data Flow Summary

```
Git commits (homelab-iac / lab-runner)
  → curate_wiki detects changed files
    → query_rag (port 8002) for context
      → LLM (agx-orin or z170n) synthesizes page
        → wiki_write SSHes to wiki host, commits .md
          → OtterWiki (port 8080) serves updated page

Code inspection request
  → Scout & Surgeon calls raphael-mapper (port 8003)
    → AST / Contract / Config summary returned (~1.5k–3k tokens)
      → LLM plans precise edit
```

---

## Learning

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:11 AM EST.*
