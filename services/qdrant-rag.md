# Service Deep-Dive: Qdrant Vector DB & Raphael-RAG

## Overview

The Raphael RAG (Retrieval-Augmented Generation) stack provides semantic search over homelab documentation and infrastructure-as-code files. It consists of two tightly coupled components: a **Qdrant** vector database for storing and querying embeddings, and a **Raphael-RAG** FastAPI sidecar that handles document chunking, embedding generation, indexing, and deduplicated search. Both run on the **Orin Nano** (192.168.1.116) and are wired into the broader Raphael toolchain so the LLM can retrieve relevant context before answering questions.

---

## What Is Installed & Configured

| Component | Host | Port | Runtime | Storage Path |
|-----------|------|------|---------|--------------|
| Qdrant Vector DB | Orin Nano | `6333` | Docker container (`raphael-qdrant`) | `/opt/raphael-rag/qdrant_storage` |
| Raphael-RAG Sidecar | Orin Nano | `8002` | systemd (`raphael-rag.service`) via Uvicorn | `/opt/raphael-rag/server.py` |
| Embedding Model Cache | Orin Nano | — | On-disk cache | `/opt/raphael-rag/cache` |
| Sync Client (`sync_rag.py`) | ai-master | — | Python tool (invoked by Raphael) | `~/.cache/raphael_rag_hashes.json` |

---

## Component Roles in Plain English

### Qdrant Vector Database

Qdrant is an open-source vector similarity search engine. In this homelab it stores 384-dimensional embeddings of text chunks from every `.md`, `.yaml`, `.yml`, and `.py` file across the `homelab-iac` and `lab-runner` repositories. When Raphael needs to answer a question, it sends a query embedding to Qdrant, which returns the most semantically similar chunks using cosine distance. Qdrant runs as a single Docker container with persistent storage on local NVMe, ensuring vectors survive reboots.

### Raphael-RAG Sidecar (`server.py`)

This is a FastAPI application that acts as the intelligent layer between raw documents and the vector store. It provides:

- **`POST /index`** — Accepts batches of documents, chunks them intelligently, generates embeddings using the `BAAI/bge-small-en-v1.5` model via FastEmbed, and upserts them into Qdrant. Supports a `reset` flag to wipe and rebuild the collection.
- **`POST /search`** — Accepts a natural-language query, embeds it with the BGE query prefix (`"Represent this sentence for searching relevant passages: "`), queries Qdrant for the top matches, deduplicates results by content hash, and returns scored results with source attribution.
- **`GET /health`** — Simple liveness check.

The chunking logic is markdown-aware: it splits on double newlines, keeps headings attached to their content blocks, and uses a 900-character chunk size with 140-character overlap to preserve context across boundaries.

### Sync Client (`sync_rag.py`)

This is a Raphael tool that runs on the ai-master node. It walks both Git repositories, computes SHA-256 hashes of each file's content, compares against a local hash cache, and only sends changed files to the RAG server in batches of 15. This incremental approach avoids re-indexing thousands of unchanged files on every sync.

---

## How It's Deployed & Wired Together

### Deployment via Ansible

The stack is provisioned through two playbooks depending on the deployment phase:

| Playbook | Target | Purpose |
|----------|--------|---------|
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Full initial deployment: directories, venv, Qdrant container, server.py, systemd unit |
| `deploy_rag.yml` | `orin-nano` | Incremental update: copies new `server.py` from `files/raphael-rag/` and restarts the service |

The `deploy_rag.yml` playbook uses a handler to restart `raphael-rag.service` only when `server.py` actually changes.

### Under the Hood: Ports & Data Flow

```
┌─────────────────────────────────────────────────────────┐
│  ai-master (192.168.1.x)                               │
│                                                         │
│  sync_rag.py ──POST /index──► http://192.168.1.116:8002│
│  (Raphael tool)                                         │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│  Orin Nano (192.168.1.116)                             │
│                                                         │
│  ┌──────────────────┐       ┌───────────────────────┐  │
│  │ raphael-rag      │──────►│ raphael-qdrant        │  │
│  │ :8002 (Uvicorn)  │:6333  │ (Docker, Qdrant)      │  │
│  │                  │       │ /opt/raphael-rag/      │  │
│  │ FastEmbed        │       │   qdrant_storage/      │  │
│  │ bge-small-en-v1.5│       └───────────────────────┘  │
│  └──────────────────┘                                   │
└─────────────────────────────────────────────────────────┘
```

1. **Qdrant container** is launched with `docker run -d --name raphael-qdrant --restart unless-stopped -p 6333:6333 -v /opt/raphael-rag/qdrant_storage:/qdrant/storage qdrant/qdrant:latest`. The `--restart unless-stopped` policy ensures it comes back after reboots.

2. **Raphael-RAG server** runs inside a Python venv at `/opt/raphael-rag/venv` with dependencies: `fastapi`, `uvicorn`, `qdrant-client`, and `fastembed`. It connects to Qdrant at `http://localhost:6333` (same host).

3. **Collection configuration**: A single collection named `homelab_knowledge` is created with 384-dimensional vectors and cosine distance — matching the output dimensionality of `bge-small-en-v1.5`.

4. **RAG URL in config**: The `config.py` on ai-master exposes `RAG_URL = "http://192.168.1.116:8002"`, which other Raphael tools use for semantic search during LLM prompt construction.

### Embedding Model Details

| Setting | Value |
|---------|-------|
| Model | `BAAI/bge-small-en-v1.5` |
| Dimensions | 384 |
| Distance metric | Cosine |
| Query prefix | `"Represent this sentence for searching relevant passages: "` |
| Cache path | `/opt/raphael-rag/cache` |

The model is downloaded automatically by FastEmbed on first use and cached locally so subsequent restarts don't re-download.

### Deduplication Strategy

The search endpoint fetches `limit * 2` raw hits from Qdrant, then deduplicates by content hash (first 16 chars of SHA-256). This prevents near-identical chunks from overlapping documents from crowding out diverse results. The `sync_rag.py` client uses the same hashing approach to skip unchanged files during indexing.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:39 UTC.*
