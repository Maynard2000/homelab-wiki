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
3. Creates the directory, writes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/otterwiki`).

### Auto-Curation Pipeline

The **`curate_wiki`** tool runs a continuous low-priority learner loop:

- **State file:** `~/.cache/raphael_wiki_state.json` — tracks paused state, last IaC/runner SHA, pending files, and curated subjects.
- **Discovery:** `_wiki_planner.py` diffs the last 15 commits in `homelab-iac` and `lab-runner` repos to find changed files, then synthesizes wiki subjects.
- **RAG enrichment:** Queries `RAG_URL/search` (top-k=5) to pull relevant context from the vector store.
- **LLM selection:** Probes `agx-orin` and `z170n` health endpoints; picks the first responsive node for synthesis.
- **Remote page listing:** SSHes into the wiki host and runs `find` to enumerate existing `.md` pages (max depth 4).
- **Home page update:** Regenerates the wiki index with timestamped tracks and subject links.
- **User-busy guard:** Pauses curation if any active web task is running or the user was active within the last 20 seconds.

---

## `raphael-mapper` (Port `8003`)

### What It Is

A stateless FastAPI microservice that parses source code repositories on the fly. Instead of reading entire files (which burns tokens), Raphael's **Scout & Surgeon** pipeline calls the mapper to get a compact structural summary: ~1.5k–3k tokens per file.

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

1. **Python** (`parsers/py_parser.py` via stdlib `ast`): Extracts classes, functions, imports, and decorators into a structured AST summary.
2. **Web Contract Map**: Parses route definitions and API contracts.
3. **Config Key Map**: Extracts configuration keys and their values from config files.

### Data Flow

```
Raphael (lab-runner)
  → HTTP POST to agx-orin:8003
    → raphael-mapper parses target file
      → Returns compact AST/contract summary (~1.5k–3k tokens)
        → Raphael uses summary for code-editing decisions
```

---

## How They Wire Together

- **OtterWiki** is the human-readable output layer — all documentation, deep-dives, and runbooks live here as Markdown.
- **`raphael-mapper`** is the code-intelligence input layer — it feeds structural code summaries back to Raphael's reasoning pipeline.
- **RAG sync** (recent commits `aafa184`, `dfe0085`): OtterWiki content is now included in `sync_rag`, meaning wiki pages are indexed into the vector store on every commit. Deleted document paths are sent during incremental sync to keep the index clean.
- **Qdrant** (port `6333`) on `sandbox` (`192.168.1.99`) serves as the vector store backing RAG search.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
| :--- | :--- | :--- |
| **AST** | Abstract Syntax Tree | `raphael-mapper` parses code into ASTs to produce token-efficient summaries instead of full file reads. |
| **RAG** | Retrieval-Augmented Generation | Wiki pages are synced into the vector store so Raphael can retrieve relevant docs during reasoning. |
| **KV-cache** | Key-Value Cache | Caches attention key/value pairs during LLM inference; relevant to why token-efficient inputs (via mapper) reduce memory pressure. |
| **SHA** | Secure Hash Algorithm | Git commit SHAs are tracked in `curate_wiki` state to detect new changes since last curation pass. |
| **TTS** | Text-to-Speech | `raphael-tts.service` (port `8880`) is co-located; converts text responses to audio. |
| **STT** | Speech-to-Text | `raphael-stt.service` (port `8001`) transcribes voice input. |
| **IaC** | Infrastructure as Code | The `homelab-iac` repo contains Ansible playbooks that deploy and configure all services. |
| **venv** | Virtual Environment | `raphael-mapper` runs in an isolated Python venv to avoid dependency conflicts. |
| **setgid** | Set Group ID | The `2775

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:39 AM EST.*
