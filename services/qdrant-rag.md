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

### Raphael-RAG FastAPI Sidecar

The sidecar (`server.py`) is a Python FastAPI application served via Uvicorn on port `8002`. It exposes two main endpoints:

- **`POST /index`** — Accepts a batch of documents (with `source`, `path`, `text` fields), chunks them, generates embeddings via FastEmbed, and upserts vectors into Qdrant. Also accepts a `deleted` list and a `reset` flag for full rebuilds.
- **`POST /search`** — Accepts a query string, optional filters (`source`, `status`, `project`, `target_hw`), and a `limit`. It embeds the query, performs a cosine-similarity search in Qdrant, and returns the top-k matching chunks.

The embedding model is **`BAAI/bge-small-en-v1.5`**, a lightweight 384-dimension model cached at `/opt/raphael-rag/cache`. A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries for better retrieval accuracy.

### Sync Client (`sync_rag.py`)

This tool runs on `ai-master` and orchestrates the indexing pipeline:

1. **Collects documents** from three sources:
   - `homelab-iac` repo (local `~/homelab-iac`)
   - `lab-runner` repo (local `~/lab-runner`)
   - **OtterWiki** (remote, via SSH to `WIKI_HOST` at `/opt/otterwiki/app-data/repository`)
2. **Filters** to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` directories.
3. **Redacts secrets** via `redact_text()` before indexing.
4. **Computes SHA-256 hashes** per document and compares against `~/.cache/raphael_rag_hashes.json` to identify only changed files (incremental sync).
5. **Detects deletions** by comparing current keys against previous hash cache.
6. **POSTs** the delta (new/changed docs + deleted paths) to `RAG_URL/index`.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` handles full provisioning:

1. Creates directory structure under `/opt/raphael-rag/`
2. Launches the Qdrant Docker container (idempotent — checks if container exists)
3. Creates a Python venv at `/opt/raphael-rag/venv`
4. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed`
5. Writes `server.py` to `/opt/raphael-rag/server.py`

### Data Flow

```
ai-master (sync_rag.py)
  │
  ├─ Reads homelab-iac, lab-runner locally
  ├─ SSHs to WIKI_HOST for OtterWiki .md files
  │
  └─ POST /index ──► agx-orin:8002 (Raphael-RAG sidecar)
                          │
                          ├─ Chunks & embeds via FastEmbed (bge-small-en-v1.5)
                          └─ Upserts vectors ──► localhost:6333 (Qdrant)
```

At query time, Raphael's harness calls `rag_search` which hits `POST /search` on the same sidecar, retrieving relevant chunks to ground LLM responses.

### Key Configuration (from `config.py`)

- `RAG_URL` = `http://192.168.1.128:8002`
- `ORIN_HOST` = `192.168.1.128`
- `WIKI_HOST` = `ORIN_NANO_HOST` (`192.168.1.116`)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | Lets the LLM cite real homelab docs instead of hallucinating |
| **API** | Application Programming Interface | The HTTP contract between sync client and sidecar |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to detect file changes for incremental sync |
| **SSH** | Secure Shell | Protocol used to fetch OtterWiki docs remotely |
| **IaC** | Infrastructure as Code | The `homelab-iac` repo indexed is itself IaC |
| **KV** | Key-Value | Hash cache maps file paths (keys) to digests (values) |
| **TTL** | Time To Live | Docker `--restart unless-stopped` ensures Qdrant stays alive |
| **NVMe** | Non-Volatile Memory Express | Qdrant storage lives on fast local NVMe for low-latency vector search |
| **GGUF** | GPT-Generated Unified Format | Not used by RAG directly, but the embedding model is cached alongside GGUF models |
| **ONNX** | Open Neural Network Exchange | FastEmbed uses ONNX runtime internally for efficient inference |
| **Cosine Distance** | — | Similarity metric; vectors closer to 0 are more similar |
| **Ups

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:37 PM EST.*
