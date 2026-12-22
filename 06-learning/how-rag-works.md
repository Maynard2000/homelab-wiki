# Learning Guide: How RAG (Retrieval-Augmented Generation) Works

## 1. Purpose & Architecture

Retrieval-Augmented Generation ([RAG](/06-learning/how-rag-works)) solves a fundamental [LLM](/06-learning/how-rag-works) limitation: the model only knows what's in its training weights. It can't see your homelab's current state, your wiki pages, or your infrastructure files. RAG bridges this gap by **retrieving relevant documents at query time** and injecting them into the prompt, giving the LLM grounded, up-to-date context.

In this homelab, the RAG system serves as a **knowledge sidecar** running on `orin-nano`. It indexes three document sources — `homelab-iac`, `lab-runner`, and `OtterWiki` — into a Qdrant vector database, then exposes a search API that the Raphael agent queries before answering questions.

### High-Level Data Flow

```
Documents (repos + wiki)
        │
        ▼
  sync_rag.py ──► chunk & hash ──► POST /index
        │                              │
        │                        server.py (FastAPI)
        │                              │
        │                     chunk_markdown()
        │                              │
        │                     FastEmbed (BAAI/bge-small-en-v1.5)
        │                              │
        │                     Qdrant (localhost:6333)
        │
  User Query ──► POST /search ──► cosine similarity
        │                              │
        ▼                              ▼
  Top-K chunks injected into LLM prompt
```

The architecture is deliberately **two-process**: a sync client (`sync_rag.py`) that runs on the control node and a server (`server.py`) that runs on `orin-nano` alongside Qdrant. This keeps the embedding model and vector store co-located on the edge device while allowing incremental updates from anywhere on the network.

### Advanced Pattern: Graph-Augmented Code RAG

For source files, standard token-count chunking is insufficient. The homelab's code-RAG pipeline chunks by **[AST](/06-learning/how-rag-works) (Abstract Syntax Tree) boundaries** and maintains a dual index:

| Index Type | Purpose | Storage |
|---|---|---|
| Vector index | Semantic similarity search | Qdrant embeddings |
| Structural index | Dependency graph traversal | Adjacency lists |

The pipeline stages are: **Parse & Audit** → **Semantic Chunking** → **Dual-Index** → **Targeted Retrieval** → **Context Assembly** → **Patch Generation**. This lets the system answer "what else depends on this function?" without embedding queries, and avoids matching a comment instead of the actual call site.

## 2. Configuration & Components

### Server (`server.py`)

The FastAPI server on `orin-nano` exposes three endpoints:

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert or reset document vectors |
| `/search` | POST | Cosine-similarity top-K retrieval |

Key configuration constants:

- **Collection:** `homelab_knowledge`
- **Embedding model:** `BAAI/bge-small-en-v1.5` (384-dim vectors)
- **Distance metric:** Cosine similarity
- **FastEmbed cache:** `/opt/raphael-rag/cache`
- **Qdrant URL:** `http://localhost:6333`

The `chunk_markdown()` function splits documents at paragraph boundaries (double newlines), merging short blocks and headings with their following content. Chunks target **900 characters** with **140-character overlap**. Blocks exceeding the size limit are split with a sliding window.

Each chunk is embedded with a source-prefixed input: `[{source}/{path}]\n{chunk_text}`. The BGE query prefix `"Represent this sentence for searching relevant passages: "` is prepended at search time to align query and document embeddings.

### Sync Client (`sync_rag.py`)

The client runs on the control node and handles three document sources:

| Source | Method | Path |
|---|---|---|
| `homelab-iac` | Local filesystem scan | `~/homelab-iac` |
| `lab-runner` | Local filesystem scan | `~/lab-runner` |
| `otterwiki` | SSH to wiki host | `/opt/otterwiki/app-data/repository` |

**Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`

**Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`

The sync uses **SHA-256 content hashing** (truncated to 16 chars) stored in `~/.cache/raphael_rag_hashes.json` for incremental updates. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous hashes against current ones and issuing targeted deletes.

All document text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple, meaning every Raphael interaction automatically includes RAG retrieval as a grounding step. The agent cannot answer without consulting the knowledge base.

## 3. Deployment & Wiring

### Ports & Services

| Service | Host | Port | Role |
|---|---|---|---|
| Qdrant | `orin-nano` | 6333 | Vector store |
| RAG server | `orin-nano` | (FastAPI) | Embed + search API |

The RAG server connects to [Qdrant](/06-learning/how-rag-works) via localhost, keeping network latency minimal on the edge device.

### Deployment via Ansible

The migration playbook `migrate-tier0-to-orin-nano.yml` deploys the full stack to `orin-nano`, including Qdrant storage initialization and the FastEmbed model cache. The playbook uses `qdrant_client` imports (`PointStruct`, `VectorParams`) to ensure the collection schema is correct post-deploy.

### Operational Flow

1. **Initial index:** Run `sync_rag.py --reset` to clear and rebuild the entire collection.
2. **Incremental sync:** Run `sync_rag.py` normally — only changed files are re-embedded.
3. **Query:** The Raphael agent calls `POST /search` with the user's query, receives top-K chunks, and injects them into the LLM context window.
4. **Health check:** `GET /health` returns point count and model status for monitoring.

The `RAG_URL` is configured in `config.py` on the control node, pointing to the `orin-nano` FastAPI endpoint. The `_rag_node_label()` helper resolves the hostname from `lab-runner/inventory.json` for logging and display purposes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents before generating an LLM response, grounding answers in real data |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking and dependency analysis |
| **FastAPI** | A Python web framework used to serve the RAG search/index API endpoints |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy GPU dependencies |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search |
| **Cosine similarity** | A measure of similarity between two vectors (0–1 range); higher means more semantically related |
| **Embedding** | A fixed-length numerical vector representation of text that captures semantic meaning |
| **Chunk** | A segment of a document (here ~900 chars) that is individually embedded and stored for retrieval |
| **Overlap** | Characters shared between consecutive chunks to preserve context at chunk boundaries |
| **Top-K** | The number of most-similar results returned from a vector search (

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:23 PM EST.*
