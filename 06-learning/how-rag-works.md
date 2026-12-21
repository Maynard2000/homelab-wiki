# Learning Guide: How RAG (Retrieval-Augmented Generation) Works

## 1. Purpose & Architecture

Retrieval-Augmented Generation (RAG) solves a fundamental LLM limitation: the model only knows what's in its training weights. It can't see your homelab's current state, your wiki pages, or your infrastructure files. RAG bridges this gap by **retrieving relevant documents at query time** and injecting them into the prompt, giving the LLM grounded, up-to-date context.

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

The architecture is deliberately **two-process**: a sync client (`sync_rag.py`) that runs on the control node and a server (`server.py`) that runs on `orin-nano` alongside Qdrant. This keeps the embedding model and vector store co-located on the edge device while allowing incremental updates from anywhere.

### Why Not Just One Big Prompt?

You *could* stuff every wiki page into a prompt, but context windows are finite and expensive. RAG retrieves only the **top-K most relevant chunks** for a given query, keeping prompts lean and responses grounded. The trade-off is that retrieval quality depends heavily on chunking strategy and embedding model choice.

### Advanced Pattern: Graph-Augmented Code RAG

For source code specifically, standard RAG (chunk by token count or paragraph breaks) falls short. The homelab's code RAG pipeline uses **AST (Abstract Syntax Tree) boundaries** for semantic chunking, splitting at function/class/block boundaries while preserving parent-child relationships.

The pipeline has six stages:

| Stage | What Happens |
|---|---|
| Parse & Audit | AST parse → static analysis → issue extraction |
| Semantic Chunking | Split at function/class/block boundaries |
| Dual-Index | Vector index + structural dependency graph |
| Targeted Retrieval | Audit metadata filters retrieval scope |
| Context Assembly | Prompt built from retrieved chunks only |
| Patch Generation | LLM produces unified diff, validated against AST |

The **dual-index** approach stores both vector embeddings (for semantic search) and a directed graph where edges represent "calls", "imports", "inherits", and "references". This lets you answer structural questions like *"what else depends on this function?"* without needing an embedding query. The trade-off: dual indexing doubles storage and adds write latency, but pure vector search on code returns semantically similar yet structurally irrelevant results — matching a comment instead of the actual call site.

## 2. Configuration & Components

### Core Components

| Component | Role |
|---|---|
| `sync_rag.py` | Client-side sync script; chunks & hashes docs, POSTs to server |
| `server.py` | FastAPI server on `orin-nano`; handles `/index` and `/search` |
| FastEmbed | Embedding model (`BAAI/bge-small-en-v1.5`) for vectorization |
| Qdrant | Vector database on `orin-nano` (`localhost:6333`) |

### Embedding Model

The system uses **FastEmbed** with the `BAAI/bge-small-en-v1.5` model — a small, efficient embedding model optimized for CPU inference. This is critical on `orin-nano`, which lacks a dedicated GPU. The model converts text chunks into dense vector representations that Qdrant stores and searches via **cosine similarity**.

### Chunking Strategy

`chunk_markdown()` in `server.py` handles document splitting. For markdown/wiki content, it respects heading boundaries and paragraph breaks. For code files, the AST-aware chunker splits at function and class boundaries, preserving structural relationships in the payload metadata.

### Indexing Payload

Each indexed chunk stores metadata alongside its vector embedding, including source file path, heading context, and (for code) structural relationship data. This metadata enables **filtered retrieval** — for example, when the auditor flags an issue, the retrieval query combines a semantic query with structural filters to narrow scope.

### Relevance Filtering via Audit Metadata

When the auditor flags an issue (e.g., *"unhandled exception in `process_data` at line 47"*), the retrieval query is not just the error message. It's a structured query combining a semantic component with structural filters that constrain which AST nodes are searched, dramatically improving precision for code-related questions.

## 3. Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---|---|---|
| Qdrant | `orin-nano` | `6333` |
| RAG Server (FastAPI) | `orin-nano` | configured in `server.py` |

Qdrant listens on `localhost:6333` on `orin-nano`. The FastAPI server (`server.py`) runs alongside it, exposing `/index` for document ingestion and `/search` for query-time retrieval.

### Environment & Dependencies

The deployment relies on the Qdrant Python client (`qdrant_client`), which provides `PointStruct` and `VectorParams` for programmatic collection management. The `FASTEMBED_CACHE` environment variable controls where the embedding model cache is stored on disk — important for avoiding re-downloads on restart.

### Playbook Integration

The migration playbook `migrate-tier0-to-orin-nano.yml` in `homelab-iac` handles deploying the RAG stack to `orin-nano`. This playbook sets up Qdrant, configures the FastAPI server, and ensures the embedding model cache is properly initialized.

### Sync Workflow

1. **Trigger:** `sync_rag.py` runs on the control node (manually or via cron/CI).
2. **Chunk & Hash:** Documents are chunked and hashed for change detection — only new or modified chunks are sent.
3. **POST /index:** Chunks are sent to `server.py`, which embeds them via FastEmbed and upserts into Qdrant.
4. **Query:** When Raphael needs context, it POSTs to `/search`, receives top-K chunks, and injects them into the LLM prompt.

The incremental hashing means re-syncing is fast — unchanged documents are skipped entirely.

### Operational Notes

- **Co-location matters:** FastEmbed and Qdrant run on the same device (`orin-nano`) to minimize latency between embedding generation and vector search.
- **Three sources:** The sync covers `homelab-iac` (infrastructure code), `lab-runner` (CI/CD configs), and `OtterWiki` (documentation) — giving Raphael grounded knowledge across the full homelab.
- **CPU-only inference:** The `bge-small-en-v1.5` model is chosen specifically for CPU efficiency on the Jetson-class hardware in `orin-nano`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before asking an LLM a question, so the answer is grounded in real data rather than just training weights. |
| **LLM** | Large Language Model — the AI model (like GPT or Llama) that generates text responses. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure that tools use to understand functions, classes, and their relationships without running the code. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:42 AM EST.*
