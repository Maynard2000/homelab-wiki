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

For source code specifically, standard token-count chunking is insufficient. The homelab's code-audit pipeline uses **[AST](/06-learning/how-rag-works) (Abstract Syntax Tree) boundary chunking** with a dual-index strategy:

| Index Type | Purpose | Storage |
|---|---|---|
| Vector index | Semantic similarity search | Qdrant embeddings |
| Structural index | Dependency graph traversal | Adjacency lists |

The pipeline stages are: **Parse & Audit** → **Semantic Chunking** (split at function/class boundaries) → **Dual-Index** → **Targeted Retrieval** (filtered by audit metadata) → **Context Assembly** → **Patch Generation**. This lets the system answer "what else depends on this function?" without embedding queries, and avoids the common pitfall where pure vector search matches a comment instead of the actual call site.

## 2. Configuration & Components

### Server (`server.py`)

The FastAPI server on `orin-nano` exposes three endpoints:

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert or reset document vectors |
| `/search` | POST | Cosine similarity query |

**Key configuration values:**

- **Collection:** `homelab_knowledge`
- **Embedding model:** `BAAI/bge-small-en-v1.5` (384-dimension vectors)
- **Distance metric:** Cosine similarity
- **Query prefix:** `"Represent this sentence for searching relevant passages: "` (required by BGE models for asymmetric retrieval)
- **FastEmbed cache:** `/opt/raphael-rag/cache`
- **Qdrant:** `http://localhost:6333`

### Chunking Strategy (`chunk_markdown`)

Documents are split into chunks of **900 characters** with **140 characters of overlap**. The algorithm:

1. Split on double-newline boundaries (paragraph blocks)
2. Merge short blocks (<90 chars) and headings with the next block
3. Accumulate blocks up to the size limit
4. For oversized blocks, slide a window with overlap

Each chunk is embedded with a source-path prefix (`[source/path]\n`) to give the model provenance context.

### Sync Client (`sync_rag.py`)

The client runs on the control node and handles:

- **Document collection:** Walks `homelab-iac`, `lab-runner`, and fetches wiki pages via SSH from `OtterWiki` (`/opt/otterwiki/app-data/repository`)
- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skip directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Incremental hashing:** SHA-256 digests (first 16 chars) cached in `~/.cache/raphael_rag_hashes.json` — only changed or new files are re-indexed
- **Deletion detection:** Stale keys (files removed from source) trigger point deletion on the server
- **Redaction:** All text passes through `redact_text()` before indexing to strip secrets

### Capability Gate Integration

The `capability_gate.py` module ensures `rag_search` is always included in the **core grounding tools** list alongside `read_inventory`, `read_file`, `repo_map`, `grep_repo`, `wiki_search`, and others. This means every Raphael interaction automatically has RAG available without explicit tool invocation.

## 3. Deployment & Wiring

### Ports & Network

| Service | Host | Port | Protocol |
|---|---|---|---|
| Qdrant | `orin-nano` | 6333 | HTTP |
| RAG server | `orin-nano` | (FastAPI) | HTTP |

The RAG server binds to localhost on `orin-nano`; Qdrant is accessed at `localhost:6333` from the same machine. External access flows through the FastAPI layer only.

### Deployment Steps

1. **Qdrant** runs as a service on `orin-nano` with persistent storage
2. **FastEmbed cache** is pre-populated at `/opt/raphael-rag/cache` to avoid downloading the model on first query
3. **`server.py`** starts with the FastAPI app; `ensure_collection()` creates the `homelab_knowledge` collection if it doesn't exist
4. **`sync_rag.py`** is invoked by the Raphael agent as a tool (`TOOL_NAME = "sync_rag"`) — it can run in full-reset mode or incremental mode
5. The **migrate-tier0-to-orin-nano** Ansible playbook (`migrate-tier0-to-orin-nano.yml`) handles Qdrant client setup including `PointStruct` and `VectorParams` imports

### Index Lifecycle

```
Reset:    DELETE collection → recreate → full re-index
Incremental: hash-compare → index changed → delete stale points
```

Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, making upserts idempotent. Each point carries payload metadata: `source`, `path`, `chunk`, `hash`, and `text`.

### Search Flow

When Raphael receives a query, `rag_search` sends a `POST /search` with the query string and a `limit` (default 5). The server prepends the BGE query prefix, embeds the query, runs a cosine similarity search against Qdrant, and returns the top-K chunks with their source metadata for prompt injection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt to ground responses in real data |
| **LLM** | Large Language Model — the AI model (e.g., Claude) that generates text based on prompts |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking and dependency analysis |
| **FastAPI** | A Python web framework used to build the RAG server's HTTP API |
| **FastEmbed** | A lightweight Python library for running embedding models locally without heavy dependencies |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:43 PM EST.*
