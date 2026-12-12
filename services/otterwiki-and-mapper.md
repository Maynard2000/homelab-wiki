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
3. Creates the directory, writes the file, then runs `git add` + `git commit` as user `Raphael <raphael@homelab.local>`.
4. Returns the published URL at `http://wiki.home/<path>`.

### Automated Curation Pipeline

The **`curate_wiki`** tool orchestrates continuous wiki maintenance:

- **Discovery:** Tracks Git HEAD SHAs for `homelab-iac` and `lab-runner` repos. On each run, it diffs the last 15 commits to find changed files and queues them as pending subjects.
- **Planning:** `_wiki_planner.py` synthesizes subjects from playbook directories, tool files, and RAG hits. It picks an available LLM endpoint (`agx-orin` or `z170n`) by health-checking `/health` on each.
- **State tracking:** A JSON state file at `~/.cache/raphael_wiki_state.json` persists paused status, pending files, last-curated timestamps, and a cursor for incremental processing.
- **User-awareness:** The curator checks `web.TASKS` for active user tasks and respects a 20-second idle window before running, avoiding interference.
- **Home page:** Auto-generates a `# Raphael Homelab Knowledge Base` index page with tracks and timestamps.

---

## `raphael-mapper` (AST Repo Mapper)

### What It Is

A stateless FastAPI microservice that parses source code repositories on the fly. Instead of reading entire files (which can cost 10k+ tokens), the mapper produces structured summaries — AST outlines, web contract maps, and config key maps — in ~1.5k–3k tokens. This powers Raphael's **Scout & Surgeon** code-editing pipeline.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Target Host** | `agx-orin` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python venv) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Supported Parsers

1. **Python** (`parsers/py_parser.py` via stdlib `ast`): Extracts classes, functions, imports, and decorators into a compact tree.
2. **Web Contract Map**: Identifies API endpoints, routes, and HTTP methods.
3. **Config Key Map**: Extracts configuration keys and their locations.

### Data Flow

```
Source repo → raphael-mapper (port 8003) → AST/Contract/Config JSON
                                                    ↓
                              Raphael Scout & Surgeon pipeline
                                                    ↓
                              Token-efficient code edits (~1.5k–3k tokens)
```

---

## How They Wire Together

- **OtterWiki** stores documentation; `curate_wiki` auto-generates and updates pages from Git diffs and RAG queries.
- **`raphael-mapper`** provides structured code intelligence consumed by the agent's editing pipeline.
- Both services run on the same host (`agx-orin` / wiki host) and are managed by systemd, ensuring restart-on-failure and boot-time activation.
- The **RAG sync pipeline** (commit `aafa184`) includes OtterWiki content in `sync_rag`, keeping the vector store current with wiki changes on every commit.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
| :--- | :--- | :--- |
| **AST** | Abstract Syntax Tree | The core data structure `raphael-mapper` produces — a tree representation of source code that enables token-efficient inspection without reading full files. |
| **RAG** | Retrieval-Augmented Generation | The pipeline that indexes wiki and repo content into a vector store so the LLM can retrieve relevant context. OtterWiki pages are synced into RAG on every commit. |
| **IaC** | Infrastructure as Code | The `homelab-iac` repo containing Ansible playbooks that deploy OtterWiki and `raphael-mapper`. The curator tracks IaC changes to discover new wiki subjects. |
| **SSH** | Secure Shell | The protocol used by `wiki_write` to remotely write and commit files to the wiki host. |
| **SQLite** | — (self-contained DB engine) | OtterWiki's metadata store — a single-file database requiring no separate server process. |
| **venv** | Virtual Environment | An isolated Python environment for `raphael-mapper`, preventing dependency conflicts with system packages. |
| **HEAD** | Git HEAD reference | The latest commit pointer in a Git repo. The curator compares HEAD SHAs to detect new changes since the last curation run. |
| **JSON** | JavaScript Object Notation | The state file format for `curate_wiki` and the output format of `raphael-mapper`'s parsed structures. |
| **API** | Application Programming Interface | `raphael-mapper` exposes a FastAPI HTTP interface on port 8003 for code parsing requests. |
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:01 PM EST.*
