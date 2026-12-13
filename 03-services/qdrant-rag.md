# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

The Qdrant Vector DB and **raphael-rag** sidecar form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings; raphael-rag is a FastAPI application that sits alongside it, handling document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

The architecture is intentionally lightweight and co-located. Both services run on the **Orin** host (`orin` / `192.168.1.128`), with raphael-rag connecting to Qdrant over localhost (`http://localhost:6333`). This avoids network hops for the embedding-heavy workload and keeps the attack surface minimal. The raphael-rag service exposes its API on port **8002**, reachable at `http://192.168.1.128:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (192.168.1.128)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag   │────▶│  Qdrant DB    │   │
│  │  :8002         │     │  :6333        │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                   │
└──────────┼───────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Models (Pydantic)

The FastAPI app defines request/response schemas:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem`s plus a `reset` boolean to wipe and rebuild the index.
- **`SearchReq`** — a query string for semantic search.

### sync_rag.py — Index Builder

The `sync_rag` tool in lab-runner is the primary mechanism for populating and maintaining the index. It performs incremental updates by hashing document content (SHA-256, first 16 hex chars) and comparing against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new documents are re-indexed.

**Sources collected:**

| Source | Location | Filter |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | Same extensions |
| `otterwiki` | Remote via SSH | All `.md` files |

Skipped directories include `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text passes through `redact_text()` before indexing to strip secrets.

Stale documents (present in the previous hash cache but no longer on disk) are detected and deleted from the Qdrant collection via `FilterSelector` point deletion.

## Deployment & Wiring

### Ports

| Service | Host | Port |
|---|---|---|
| Qdrant | `orin` (`192.168.1.128`) | 6333 |
| raphael-rag | `orin` (`192.168.1.128`) | 8002 |

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin Nano or Orin host. It templates `server.py` with the correct `qdrant_port` and `rag_root` variables, ensuring the embedder cache path and Qdrant connection string are set correctly for the target environment.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG) to the Orin Nano. The templated `server.py` in this playbook mirrors the same structure, confirming the service can run on either node depending on workload distribution.

### Environment Variables

From `config.py`, the key RAG-related variable is:

```
RAG_URL=http://192.168.1.128:8002
```

This is consumed by `sync_rag.py` to determine the index endpoint (`{RAG_URL}/index`) and by the Raphael assistant to query for relevant context. The `WIKI_HOST` variable defaults to the Orin Nano host (`192.168.1.116`), from which OtterWiki markdown files are pulled via SSH for indexing.

### Operational Flow

1. `sync_rag.py` collects documents from three sources, redacts secrets, and diffs against the hash cache.
2. Changed documents are POSTed to `RAG_URL/index` as an `IndexReq` payload.
3. raphael-rag embeds each document using `bge-small-en-v1.5` and upserts points into the `homelab_knowledge` Qdrant collection.
4. When Raphael needs context, it sends a query to raphael-rag's search endpoint. The query is prefixed with the BGE search instruction, embedded, and matched against the collection using cosine similarity.
5. Top-k results are returned as source-attributed text chunks for LLM prompt injection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, reducing hallucination and grounding answers in real data. |
| **Qdrant** | An open-source vector similarity search engine. It stores numerical embeddings and finds the most similar vectors to a query, enabling semantic search. |
| **FastAPI** | A modern Python web framework for building APIs. Used here to expose the RAG indexing and search endpoints. |
| **Pydantic** | A Python data validation library. Used to define typed request/response models for the API. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy ML frameworks. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dimension vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical direction) to 1 (orthogonal). Lower is more similar. |
| **SHA-25

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:18 PM EST.*
