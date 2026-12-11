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

Qdrant runs as a Docker container named `raphael-qdrant` with `--restart unless-stopped`. It stores **384-dimensional vectors** using cosine distance in a collection called `homelab_knowledge`. The container maps host port `6333` to the internal Qdrant API and bind-mounts `/opt/raphael-rag/qdrant_storage` for persistent storage.

### Raphael-RAG Sidecar

The Raphael-RAG sidecar is a FastAPI application running on port `8002`. It handles the following tasks:
- **Document Chunking:** Splits large documents into smaller chunks.
- **Embedding Generation:** Generates vector embeddings for each chunk using a pre-trained model.
- **Indexing:** Stores the embeddings in the Qdrant vector database.
- **Deduplicated Search:** Ensures that only unique chunks are indexed, avoiding duplicates.

### Sync Client (`sync_rag.py`)

The `sync_rag.py` script is responsible for synchronizing the documents across the `homelab-iac`, `lab-runner`, and **OtterWiki** repositories with the Qdrant vector database. It performs the following steps:
- **Hash Calculation:** Calculates SHA-256 hashes of all relevant files to determine if they have changed.
- **Incremental Sync:** Only updates the Qdrant database with files that have changed, using the hash map stored in `~/.cache/raphael_rag_hashes.json`.
- **Document Processing:** Processes each document, chunking it and generating embeddings, before indexing it in Qdrant.

---

## Deployment and Wiring Together

### Ports

- **Qdrant Vector DB:** Listens on port `6333` for incoming connections.
- **Raphael-RAG Sidecar:** Listens on port `8002` for incoming requests.

### Systemd Units

- **Qdrant Service:** Managed by `raphael-qdrant.service`, which ensures the Qdrant container runs continuously.
- **Raphael-RAG Service:** Managed by `raphael-rag.service`, which starts the FastAPI application.

### Playbooks

- **`deploy-orin-rag.yml`**: Deploys Qdrant and the Raphael-RAG sidecar on `agx-orin`.
- **`sync_rag.py`**: Incrementally syncs documents from the repositories to Qdrant.

### Data Flows

1. **Document Collection:** The `sync_rag.py` script collects documents from the `homelab-iac`, `lab-runner`, and **OtterWiki** repositories.
2. **Hash Calculation:** Calculates SHA-256 hashes for each document to determine if it has changed.
3. **Incremental Sync:** Only updates Qdrant with documents that have changed.
4. **Document Processing:** Chunks the documents and generates embeddings using the FastEmbed model.
5. **Indexing:** Indexes the embeddings in the Qdrant vector database.
6. **Search:** Raphael-RAG retrieves the most relevant chunks from Qdrant to answer questions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Qdrant:** A vector database that stores and retrieves high-dimensional data efficiently.
- **FastAPI:** A modern, fast (high-performance), web framework for building APIs with Python 3.7+ based on standard Python type hints.
- **Docker:** A platform that uses OS-level virtualization to package and run applications inside software containers.
- **SHA-256:** A cryptographic hash function that produces a 256-bit (32-byte) hash value.
- **Incremental Sync:** A method of updating data by only transferring changes, rather than the entire dataset.
- **FastEmbed:** A library for generating vector embeddings of text data.
- **Systemd:** A system and service manager for Linux operating systems.
- **Ansible:** An open-source automation tool for configuration management, application deployment, and task automation.

These components and concepts work together to create a robust and efficient system for managing and querying semantic data in the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:21 AM EST.*
