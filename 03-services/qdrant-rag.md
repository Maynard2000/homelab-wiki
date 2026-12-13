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
- **raphael-rag**: A FastAPI application that handles document ingestion, embedding generation, and semantic search.
- **sync_rag.py**: A Python script that runs on the **lab-runner** node, collecting documents from specified sources, hashing them, and pushing only changed or new content to raphael-rag.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Orin (192.168.1.128)**:
  - **8002**: raphael-rag API
  - **6333**: Qdrant DB

- **lab-runner**:
  - **N/A**: raphael-rag and Qdrant communicate over localhost.

### systemd

#### raphael-rag.service

```ini
[Unit]
Description=raphael-rag service
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/raphael-rag
ExecStart=/usr/bin/python3 -m uvicorn raphael_rag:app --host 0.0.0.0 --port 8002
Restart=always

[Install]
WantedBy=multi-user.target
```

#### qdrant.service

```ini
[Unit]
Description=Qdrant service
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/qdrant
ExecStart=/usr/bin/qdrant --port 6333
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

#### sync_rag.yml

```yaml
---
- name: Sync documents to raphael-rag
  hosts: lab-runner
  tasks:
    - name: Collect documents from repositories
      command: python3 /home/ubuntu/raphael-rag/sync_rag.py
      args:
        chdir: /home/ubuntu/raphael-rag
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Qdrant**: A vector similarity search engine used for efficient similarity search of high-dimensional data.
- **raphael-rag**: A FastAPI application that handles document ingestion, embedding generation, and semantic search.
- **BAAI/bge-small-en-v1.5**: A pre-trained embedding model used to generate embeddings for documents.
- **FastAPI**: A modern, fast (high-performance), web framework for building APIs with Python 3.7+ based on standard Python type hints.
- **UVicorn**: An ASGI server implementation for Python, used to run FastAPI applications.
- **systemd**: A system and service manager for Linux operating systems.
- **Playbook**: A script used to automate configuration management, application deployment, or other IT-related tasks using Ansible.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:40 AM EST.*
