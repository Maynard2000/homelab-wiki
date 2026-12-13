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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces embeddings for documents, which are then stored in Qdrant for efficient similarity search.

### Components

- **Qdrant**: A vector similarity search engine.
- **raphael-rag**: A FastAPI application for document ingestion, embedding generation, and semantic search.
- **sync_rag.py**: A Python script running on the **lab-runner** node that syncs documents from repositories and updates the Qdrant index.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Orin (192.168.1.128)**:
  - **8002**: raphael-rag API
  - **6333**: Qdrant DB

- **lab-runner**:
  - **8002**: sync_rag.py (for testing purposes)

### systemd

#### raphael-rag.service

```ini
[Unit]
Description=raphael-rag service
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/opt/raphael-rag
ExecStart=/usr/bin/python3 -m uvicorn raphael_rag.main:app --host 0.0.0.0 --port 8002
Restart=always

[Install]
WantedBy=multi-user.target
```

#### sync_rag.service

```ini
[Unit]
Description=sync_rag service
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/opt/raphael-rag
ExecStart=/usr/bin/python3 sync_rag.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

#### sync_rag.yml

```yaml
---
- name: Sync documents to Qdrant
  hosts: lab-runner
  tasks:
    - name: Ensure raphael-rag is installed
      pip:
        name: raphael-rag
        state: present

    - name: Run sync_rag.py
      command: /usr/bin/python3 sync_rag.py
      args:
        chdir: /opt/raphael-rag
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Qdrant**: A vector similarity search engine used for efficient storage and retrieval of document embeddings.
- **raphael-rag**: A FastAPI application that handles document ingestion, embedding generation, and semantic search.
- **BAAI/bge-small-en-v1.5**: A pre-trained embedding model used by raphael-rag to generate embeddings for documents.
- **FastAPI**: A modern, fast (high-performance) web framework for building APIs with Python 3.7+ based on standard Python type hints.
- **systemd**: A system and service manager for Linux operating systems.
- **Playbooks**: A set of instructions for automating tasks using Ansible, a configuration management and automation tool.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:43 PM EST.*
