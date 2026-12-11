# Service Deep-Dive: Qdrant Vector DB & Raphael-RAG

## Overview

The Raphael RAG stack gives the LLM semantic memory over the homelab. It pairs a **Qdrant** vector database (Docker container) with a **Raphael-RAG** FastAPI sidecar that handles document chunking, embedding generation, indexing, and deduplicated search. Together they let Raphael answer questions by retrieving the most relevant chunks from every `.md`, `.yaml`, `.yml`, and `.py` file across the `homelab-iac`, `lab-runner`, and **OtterWiki** repositories.

---

## What Is Installed & Configured

| Component | Host (`IP`) | Port |
|---------|-------------|------|
| Qdrant Vector DB | `agx-orin` (`192.168.1.128`) | `6333` |
| Raphael-RAG Sidecar | `agx-orin` (`192.168.1.128`) | `8002` |
| Sync Client (`sync_rag.py`) | `ai-master` | — |

**Storage paths on `agx-orin`:**

- `/opt/raphael-rag/qdrant_storage` — Qdrant persistent volume
- `/opt/raphael-rag/server.py` — FastAPI sidecar source
- `/opt/raphael-rag/cache` — FastEmbed model cache
- `/opt/raphael-rag/venv` — Python virtualenv

**Client-side cache on `ai-master`:**

- `~/.cache/raphael_rag_hashes.json` — SHA-256 hash map for incremental sync

> **Note:** The canonical `deploy-orin-rag.yml` targets `hosts: agx-orin`. `config.py` defaults `RAG_URL` to `http://{ORIN_HOST}:8002` (`192.168.1.128`). Legacy playbooks (`deploy_rag.yml`, `migrate-tier0-to-orin-nano.yml`) targeting `orin-nano` are superseded.

---

## What Each Component Does

### Qdrant Vector Database

Qdrant runs as a Docker container named `raphael-qdrant` with `--restart unless-stopped`. It stores **384-dimensional vectors** using cosine distance in a collection called `homelab_knowledge`. The container maps host port `6333` to the internal Qdrant API and bind-mounts `/opt/raphael-rag/qdrant_storage` to `/qdrant/storage` inside the container for persistence across restarts.

Qdrant is a purpose-built vector similarity search engine. Instead of matching keywords, it finds semantically similar text by comparing high-dimensional embeddings—numerical fingerprints of meaning. This is what allows Raphael to find relevant documentation even when the user's question uses different words than the source material.

### Raphael-RAG FastAPI Sidecar

The sidecar (`server.py`) is a Python FastAPI application running on port `8002` inside a dedicated virtualenv at `/opt/raphael-rag/venv`. It provides two core endpoints:

- **`POST /index`** — Accepts a batch of documents (with `source`, `path`, `text` fields), chunks them into overlapping passages, generates embeddings via FastEmbed, and upserts vectors into Qdrant. Also accepts a `deleted` list to remove stale entries and a `reset` flag for full re-index.
- **`POST /search`** — Accepts a query string, optional filters (`source`, `status`, `project`, `target_hw`), and a `limit`. It embeds the query, performs a cosine-similarity search against Qdrant, and returns the top-k matching passages.

The sidecar uses the **BAAI/bge-small-en-v1.5** model via FastEmbed to generate 384-dimensional embeddings. Queries are prefixed with `"Represent this sentence for searching relevant passages: "` to align with the model's asymmetric retrieval training. The model cache lives at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`).

### Sync Client (`sync_rag.py`)

This is a tool on `ai-master` that orchestrates the indexing pipeline. It:

1. **Collects documents** from three sources:
   - `homelab-iac` repo (local at `~/homelab-iac`)
   - `lab-runner` repo (local at `~/lab-runner`)
   - **OtterWiki** (remote at `WIKI_HOST`, reading from `/opt/otterwiki/app-data/repository`)
2. **Filters** to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
3. **Redacts secrets** via `redact_text()` before indexing.
4. **Computes SHA-256 hashes** (first 16 hex chars) of each document's text and compares against `~/.cache/raphael_rag_hashes.json` to detect changes.
5. **Identifies deleted files** by comparing current keys against previous hashes.
6. **Sends** only new/changed documents and deleted paths to the `/index` endpoint on `agx-orin:8002`.

This incremental approach means a typical sync only transmits files that actually changed since the last commit.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The canonical playbook is `deploy-orin-rag.yml`, targeting `hosts: agx-orin`. It performs these steps:

1. Creates directory structure under `/opt/raphael-rag/` (including `qdrant_storage` and `cache`).
2. Runs the Qdrant Docker container (`qdrant/qdrant:latest`) with port mapping `6333:6333` and volume mount for persistence.
3. Creates a Python venv at `/opt/raphael-rag/venv`.
4. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed` into the venv.
5. Writes `server.py` to `/opt/raphael-rag/server.py`.

### Data Flow

```
ai-master (sync_rag.py)
  │
  ├─ Reads homelab-iac, lab-runner locally
  ├─ SSHs to WIKI_HOST for OtterWiki .md files
  ├─ Diffs against hash cache
  │
  └─ POST http://192.168.1.128:8002/index
       │
       ├─ Chunks text (overlapping passages)
       ├─ Embeds via BAAI/bge-small-en-v1.5
       └─ Upserts into Qdrant (localhost:6333)
```

At inference time, Raphael calls `rag_search` which hits `POST http://192.168.1.128:8002/search` with the user's query, retrieves top-k chunks, and injects them into the LLM prompt as grounding context.

### Key Configuration

- `RAG_URL` in `config.py` defaults to `http://192.168.1.128:8002`
- `WIKI_HOST` defaults to `ORIN_NANO_HOST` (`192.168.1.116`)
- `SKIP_PARTS` excludes non-document directories
- `ALLOWED_EXTS` restricts indexing to `.md`, `.yaml`, `.yml`, `.py`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern: retrieve relevant docs from a vector DB, inject into LLM prompt for grounded answers |
| **API** | Application Programming Interface | The HTTP contract between sync client, sidecar, and Qdrant |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:33 AM EST.*
