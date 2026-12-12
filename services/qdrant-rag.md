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

Qdrant runs as a Docker container named `raphael-qdrant` with `--restart unless-stopped`. It stores **384-dimensional vectors** using cosine distance in a collection called `homelab_knowledge`. The container maps host port `6333` to the internal Qdrant API and bind-mounts `/opt/raphael-rag/qdrant_storage` to `/qdrant/storage` inside the container, ensuring vectors survive restarts.

Qdrant is a purpose-built vector similarity engine. Instead of matching keywords, it compares the *meaning* of text by comparing high-dimensional embeddings. When Raphael needs to answer a question, it converts the query into a vector and asks Qdrant for the nearest stored vectors — returning the most semantically relevant document chunks.

### Raphael-RAG FastAPI Sidecar

The sidecar (`server.py`) is a lightweight FastAPI application running on port `8002` inside a dedicated Python venv at `/opt/raphael-rag/venv`. It exposes two main endpoints:

- **`POST /index`** — Accepts a batch of documents (with optional deletions and a `reset` flag). Each document is chunked, embedded via the `BAAI/bge-small-en-v1.5` model through **FastEmbed**, and upserted into Qdrant as `PointStruct` objects. Deleted document paths are removed from the collection via `FilterSelector`.
- **`POST /search`** — Accepts a query string, optional filters (`source`, `status`, `project`, `target_hw`), and a `limit`. The query is prefixed with `"Represent this sentence for searching relevant passages: "` (the BGE query prefix), embedded, and sent to Qdrant as a nearest-neighbor search. Results are returned with source metadata and relevance scores.

The sidecar calls Qdrant at `http://localhost:6333` — both services share the same host, so all vector traffic stays on-loopback.

### Sync Client (`sync_rag.py`)

This is the **client-side orchestrator** running on `ai-master`. It is a tool callable by the Raphael agent harness. Its job:

1. **Collect** documents from three sources:
   - `homelab-iac` repo (local `~/homelab-iac`)
   - `lab-runner` repo (local `~/lab-runner`)
   - **OtterWiki** (remote, via SSH to `WIKI_HOST` at `/opt/otterwiki/app-data/repository`)
2. **Filter** — Only `.md`, `.yaml`, `.yml`, `.py` files are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files like `inventory.json` and `static/sw.js` are excluded.
3. **Redact** — Every document passes through `redact_text()` to strip secrets before indexing.
4. **Diff** — SHA-256 hashes (first 16 hex chars) are compared against `~/.cache/raphael_rag_hashes.json`. Only changed or new files are sent for indexing. Deleted files are tracked and sent as deletion requests.
5. **Push** — The payload (new/changed docs + deleted paths) is POSTed to `{RAG_URL}/index` on `agx-orin:8002`.

Recent commits added OtterWiki to the sync scope (`aafa184`) and ensured deleted document paths are sent during incremental sync (`dfe0085`), keeping the index clean without requiring full resets.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The canonical playbook is **`deploy-orin-rag.yml`**, targeting `hosts: agx-orin`. It performs these steps:

1. **Create directories** — `/opt/raphael-rag`, `/opt/raphael-rag/qdrant_storage`, `/opt/raphael-rag/cache` (owned by `maynard`).
2. **Run Qdrant container** — Idempotent Docker run: checks if `raphael-qdrant` already exists; if so, starts it; otherwise creates it with port mapping `6333:6333` and volume mount.
3. **Create Python venv** — `python3 -m venv /opt/raphael-rag/venv`.
4. **Install dependencies** — `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed` via pip into the venv.
5. **Write `server.py`** — The full FastAPI sidecar source is templated directly into the playbook via `ansible.builtin.copy`.

### Data Flow Diagram

```
ai-master (sync_rag.py)
  │
  ├─ Reads ~/homelab-iac, ~/lab-runner (local)
  ├─ SSH → WIKI_HOST (OtterWiki repo)
  │
  ├─ SHA-256 diff vs ~/.cache/raphael_rag_hashes.json
  │
  └─ POST http://192.168.1.128:8002/index
       │
       ▼
  agx-orin:8002 (Raphael-RAG Sidecar)
       │
       ├─ Chunk text (512 tokens, 150 overlap)
       ├─ Embed via FastEmbed (BAAI/bge-small-en-v1.5)
       ├─ Cache models at /opt/raphael-rag/cache
       │
       └─ Upsert → localhost:6333 (Qdrant)
            └─ Collection: homelab_knowledge (384-dim, cosine)

  Inference query:
  Raphael → POST http://192.168.1.128:8002/search
       │
       ├─ Prefix query with BGE search prompt
       ├─ Embed query → 384-dim vector

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:20 AM EST.*
