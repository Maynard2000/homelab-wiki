# Service Deep-Dive: Qdrant Vector DB & Raphael-RAG

## Overview

The Raphael RAG (Retrieval-Augmented Generation) stack provides semantic search over homelab documentation and infrastructure-as-code files. It consists of two tightly coupled components: a **Qdrant** vector database for storing and querying embeddings, and a **Raphael-RAG** FastAPI sidecar that handles document chunking, embedding generation, indexing, and deduplicated search. Both run on the **Orin Nano** (`192.168.1.116`) and are wired into the broader Raphael toolchain so the LLM can retrieve relevant context before answering questions.

---

## What Is Installed & Configured

| Component | Host | Port | Runtime | Storage Path |
|-----------|------|------|---------|--------------|
| Qdrant Vector DB | Orin Nano | `6333` | Docker container (`raphael-qdrant`) | `/opt/raphael-rag/qdrant_storage` |
| Raphael-RAG Sidecar | Orin Nano | `8002` | systemd (`raphael-rag.service`) via Uvicorn | `/opt/raphael-rag/server.py` |
| Embedding Model Cache | Orin Nano | — | On-disk cache | `/opt/raphael-rag/cache` |
| Python venv | Orin Nano | — | Isolated virtualenv | `/opt/raphael-rag/venv` |
| Sync Client (`sync_rag.py`) | ai-master | — | Python tool (invoked by Raphael) | `~/.cache/raphael_rag_hashes.json` |

The Ansible playbook `deploy-orin-rag.yml` (and its successor `migrate-tier0-to-orin-nano.yml`) provisions everything: directories, the Docker container, the Python venv, pip dependencies (`fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`), and writes `server.py` to disk. A lighter playbook `deploy_rag.yml` handles incremental updates by copying a new `server.py` from `files/raphael-rag/` and restarting the systemd unit.

---

## Component Roles in Plain English

### Qdrant Vector Database

Qdrant is an open-source vector similarity search engine. In this homelab it stores **384-dimensional embeddings** of text chunks from every `.md`, `.yaml`, `.yml`, and `.py` file across the `homelab-iac` and `lab-runner` repositories. When Raphael needs to answer a question, it sends a query embedding to Qdrant, which returns the most semantically similar chunks using **cosine distance**. Qdrant runs as a single Docker container with persistent storage on local NVMe, ensuring vectors survive reboots.

The container is launched with:

```
docker run -d --name raphael-qdrant --restart unless-stopped \
  -p 6333:6333 -v /opt/raphael-rag/qdrant_storage:/qdrant/storage \
  qdrant/qdrant:latest
```

The collection is named `homelab_knowledge` and is created on first boot by `ensure_collection()` in `server.py` if it doesn't already exist.

### Raphael-RAG Sidecar (`server.py`)

This is a FastAPI application that acts as the intelligent layer between raw documents and the vector store. It exposes three endpoints:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Liveness probe — confirms Qdrant connectivity and collection status |
| `/index` | POST | Accepts batches of documents, chunks them, generates embeddings, upserts into Qdrant |
| `/search` | POST | Embeds a natural-language query, retrieves top matches, deduplicates, returns scored results |

**Embedding model:** `BAAI/bge-small-en-v1.5` via the `fastembed` library. This is a lightweight 384-dimension model cached at `/opt/raphael-rag/cache` so it only downloads once.

**Chunking strategy:** The `chunk_text()` function splits documents into 900-character windows with 150-character overlap, ensuring no semantic boundary is lost between chunks.

**Deduplication on search:** The `/search` endpoint queries Qdrant for `limit * 2` results, then deduplicates by content hash (SHA-256, first 16 hex chars). This prevents near-identical chunks from crowding out diverse results. Each result includes `score`, `source`, `path`, and `text`.

**BGE query prefix:** Queries are prefixed with `"Represent this sentence for searching relevant passages: "` before embedding — this is the recommended asymmetric retrieval pattern for BGE models, improving recall.

### Sync Client (`sync_rag.py`)

This runs on **ai-master** and is the tool Raphael invokes to keep the index fresh. It:

1. Walks `~/homelab-iac` and `~/lab-runner` recursively, collecting all `.md`, `.yaml`, `.yml`, `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`).
2. Computes a SHA-256 hash of each file's content and compares against the previous run's hashes stored in `~/.cache/raphael_rag_hashes.json`.
3. Only sends **changed or new files** to the `/index` endpoint in batches of 15 documents.
4. On `reset=True`, wipes the collection and re-indexes everything from scratch.
5. Updates the local hash cache after a successful sync.

---

## How It Is Deployed & Wired Together

### Deployment Flow

```
ai-master (Ansible control)
  │
  ├─ deploy-orin-rag.yml ──────────────────────► Orin Nano (192.168.1.116)
  │    1. mkdir /opt/raphael-rag/{,qdrant_storage,cache}
  │    2. docker run raphael-qdrant (port 6333)
  │    3. python3 -m venv /opt/raphael-rag/venv
  │    4. pip install fastapi uvicorn qdrant-client fastembed
  │    5. copy server.py → /opt/raphael-rag/server.py
  │
  └─ deploy_rag.yml (incremental update) ─────► Orin Nano
       1. copy updated server.py
       2. systemctl restart raphael-rag.service
```

### Data Flow at Runtime

```
┌─────────────────────────────────────────────────────────────┐
│  ai-master                                                  │
│                                                             │
│  sync_rag.py                                                │
│    ├── reads ~/homelab-iac/**/*.md,*.yaml,*.py             │
│    ├── reads ~/lab-runner/**/*.md,*.yaml,*.py              │
│    ├── diffs against ~/.cache/raphael_rag_hashes.json      │
│    └── POST http://192.168.1.116:8002/index  (batch of 15) │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│  Orin Nano (192.168.1.116)                                 │
│                                                             │
│  server.py (port 8002, systemd: raphael-rag.service)       │
│    ├── chunk_text(900 chars, 150 overlap)                  │
│    ├── fastembed → BAAI/bge-small-en-v1.5 (384-dim)       │
│    └── upsert → Qdrant (localhost:6333)                    │
│                                                             │
│  raphael-qdrant (Docker, port 6333)                        │
│    └── collection: homelab_knowledge                       │
│        vectors: 384-dim, cosine distance                   │
│        storage: /opt/raphael-rag/qdrant_storage            │
└─────────────────────────────────────────────────────────────┘
```

### Port Map

| Service | Port | Protocol | Access |
|---------|------|----------|--------|
| Qdrant | `6333` | HTTP | localhost only (from server.py) |
| Raphael-RAG API | `8002` | HTTP | Network (ai-master calls it) |

### Configuration in `config.py`

The lab-runner's `config.py` exposes the RAG endpoint as:

```python
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_NANO_HOST}:8002")
```

This is the URL Raphael uses at query time — it sends a natural-language question to `/search`, receives scored text chunks, and injects them into the LLM prompt as grounding context.

### Key Design Decisions

- **Incremental indexing via content hashing** avoids re-embedding unchanged files, saving GPU/CPU cycles on the Orin Nano.
- **Batch size of 15** balances throughput against memory pressure on the edge device.
- **Deduplication at search time** (not index time) keeps the index simple while still returning diverse results.
- **Docker for Qdrant, systemd for the sidecar** — Qdrant is a stateful database best isolated in a container; the sidecar is a lightweight Python app that benefits from direct systemd lifecycle management and fast restarts during development.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:05 UTC.*
