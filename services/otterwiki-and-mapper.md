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

1. Validates the page path and lints the Markdown body (minimum 10 chars).
2. Base64-encodes the content and SSHes into the wiki host.
3. Creates the directory, writes the file, then runs `git add` + `git commit` as user `Raphael <raphael@homelab.local>`.
4. Returns the live URL: `http://wiki.home/<page-slug>`.

### Automated Curation (`curate_wiki`)

The **`curate_wiki`** tool runs a continuous low-priority loop that:

- **Discovers** new subjects by diffing Git commits in `homelab-iac` and `lab-runner` repos (tracked via SHA cursors in `~/.cache/raphael_wiki_state.json`).
- **Synthesizes** page subjects using LLM calls (health-checked against `agx-orin` first, falling back to `z170n`).
- **Queries RAG** (`raphael-rag` on port `8002`) for grounding context before writing.
- **Publishes** pages via `wiki_write` and updates the wiki home page with a timestamped index.
- **Respects user activity** — pauses curation when active tasks are detected or the user has been active within the last 20 seconds.

---

## `raphael-mapper` (AST Repo Mapper)

### What It Is

A stateless FastAPI microservice that parses source code on the fly into structured representations, enabling the **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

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

1. **Python** (`parsers/py_parser.py` via stdlib `ast`): Extracts classes, functions, imports, and decorators into a compact AST summary.
2. **Web Contract Map**: Parses route definitions and API contracts.
3. **Config Key Map**: Extracts configuration keys and their values from YAML/INI files.

### Data Flow

```
Source Repo → raphael-mapper (port 8003) → AST/Contract/Config JSON
                ↓
        Scout & Surgeon pipeline uses compact output
        (~1.5k–3k tokens vs. full-file reads)
```

The mapper is **stateless** — it receives a repo path or file content, parses it, and returns structured JSON. No database or persistent state is required.

---

## How They Wire Together

| Service | Port | Host |
| :--- | :--- | :--- |
| OtterWiki | `8080` | `wiki host` |
| `raphael-mapper` | `8003` | `agx-orin` (`192.168.1.116`) |
| `raphael-rag` | `8002` | `sandbox` (`192.168.1.99`) |
| `raphael-router` | `8085` | `wiki host` |
| `raphael-tts` | `8880` | `wiki host` |

**Key integrations:**

- **`curate_wiki`** queries `raphael-rag` (port `8002`) for grounding context, then writes to OtterWiki via SSH.
- **`_wiki_planner.py`** uses Python's `ast` module to introspect tool files in `lab-runner/tools/`, extracting `TOOL_NAME`, `TOOL_DESC`, and function signatures — the same AST technique `raphael-mapper` uses at scale.
- **RAG sync** (`sync_rag`) includes OtterWiki content and syncs to Qdrant on every commit, keeping the vector store current with documentation changes.
- **LLM health-checking** in `_wiki_planner.py` probes `agx-orin` and `z170n` health endpoints before selecting an inference target.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
| :--- | :--- | :--- |
| **AST** | Abstract Syntax Tree | A tree representation of source code structure. `raphael-mapper` parses repos into ASTs so Raphael can understand code without reading full files — saving tokens and context window space. |
| **RAG** | Retrieval-Augmented Generation | A technique where an LLM retrieves relevant documents before generating a response. `curate_wiki` queries `raphael-rag` to ground wiki pages in actual homelab data. |
| **TTS** | Text-to-Speech | Converts text to audio. `raphael-tts` (port `8880`) provides voice output for homelab interactions. |
| **STT** | Speech-to-Text | Converts audio to text. `raphael-stt` (

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:13 PM EST.*
