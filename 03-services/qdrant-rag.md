# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`orin` / `192.168.1.128`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://192.168.1.128:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (192.168.1.128)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag   │────▶│  Qdrant DB    │   │
│  │  :8002         │     │  :6333        │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                   │
└──────────┼──────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using **cosine distance** for similarity comparison. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable).

A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries, following the BGE model's recommended asymmetric retrieval pattern.

### Qdrant Collection

| Setting | Value |
|---|---|
| Collection name | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |

The collection is created automatically on startup via `ensure_collection()` if it does not already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents |
| `/search` | POST | Semantic search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` boolean to wipe and rebuild the collection.

### Document Sources

`sync_rag.py` collects from three origins:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The file `inventory.json` and `static/sw.js` are also skipped. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

A SHA-256 hash (truncated to 16 characters) is computed for each document's text. Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed (or that are new) are sent to the `/index` endpoint. Stale documents—those present in the previous hash cache but absent from the current collection—are identified and deleted from Qdrant. A `reset=True` flag forces a full rebuild.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost |
| raphael-rag | 8002 | 0.0.0.0 |

### Ansible Playbooks

The `deploy-orin-rag.yml` playbook deploys the raphael-rag service to the Orin Nano (and by extension the Orin). The `migrate-tier0-to-orin-nano.yml` playbook handles migration of tier-0 services including the RAG stack. Both playbooks template the `server.py` file, substituting `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://{ORIN_HOST}:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host |

### Dependencies

- **Python packages**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **External**: Qdrant vector database (running locally on port 6333)
- **SSH access**: lab-runner needs SSH access to the wiki host to collect OtterWiki markdown files

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents from a knowledge base, reducing hallucination. |
| **TLD** | Top-Level Domain (e.g., `.home` in this lab's mDNS setup). |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the raphael-rag server. |
| **Qdrant** | An open-source vector similarity search engine that stores and queries high-dimensional embeddings. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. |
| **fastembed** | A lightweight Python library for generating text embeddings without heavy dependencies. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here for change detection. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality. |
| **mDNS** | Multicast DNS — resolves `.home` hostnames on the local network without a dedicated DNS server. |
| **Playbook** | An Ansible YAML file defining automated deployment or configuration tasks. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative configuration files in version control. |

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:31 PM EST.*
