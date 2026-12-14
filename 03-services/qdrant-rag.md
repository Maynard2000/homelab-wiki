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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces embeddings for the documents, which are then stored in Qdrant for efficient similarity search.

### Components

- **Qdrant**: A vector similarity search engine that stores document embeddings.
- **raphael-rag**: A FastAPI application that handles document ingestion, embedding generation, and semantic search.
- **sync_rag.py**: A Python script that runs on the lab-runner node, collects documents from the homelab's infrastructure-as-code repositories and OtterWiki, hashes them, and pushes only changed or new content to the raphael-rag API.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Orin (192.168.1.128)**:
  - **8002**: raphael-rag API
  - **6333**: Qdrant DB

- **lab-runner**:
  - **N/A**: Runs `sync_rag.py` to sync documents to raphael-rag.

### systemd

#### raphael-rag.service

```ini
[Unit]
Description=raphael-rag service
After=network.target

[Service]
User=ubuntu
Group=ubuntu
WorkingDirectory=/opt/raphael-rag
ExecStart=/usr/bin/python3 -m uvicorn raphael_rag.main:app --host 0.0.0.0 --port 8002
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
Group=ubuntu
WorkingDirectory=/opt/qdrant
ExecStart=/usr/bin/qdrant --config /opt/qdrant/config.yaml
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
    - name: Ensure raphael-rag is running
      service:
        name: raphael-rag
        state: started
        enabled: yes

    - name: Collect documents from repositories
      command: python3 /opt/raphael-rag/sync_rag.py
      args:
        chdir: /opt/raphael-rag
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Qdrant**: A vector similarity search engine used for efficient document retrieval.
- **raphael-rag**: A FastAPI application that handles document ingestion, embedding generation, and semantic search.
- **BAAI/bge-small-en-v1.5**: A pre-trained embedding model used by raphael-rag to generate document embeddings.
- **FastAPI**: A modern, fast (high-performance) web framework for building APIs with Python 3.7+ based on standard Python type hints.
- **systemd**: A system and service manager for Linux operating systems.
- **Playbooks**: Automation scripts used to manage and configure infrastructure, often written in YAML.

---
*Curated by Raphael from Git + RAG on 2026-12-13 09:22 PM EST.*
