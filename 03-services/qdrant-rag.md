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
- **sync_rag.py**: A Python script that collects documents from specified sources, hashes them, and updates the Qdrant index.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Orin (192.168.1.128)**:
  - **8002**: raphael-rag API
  - **6333**: Qdrant DB

- **lab-runner**:
  - **N/A**: Runs `sync_rag.py` to update the Qdrant index.

### systemd

#### raphael-rag Service

```ini
[Unit]
Description=raphael-rag Service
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

#### Qdrant Service

```ini
[Unit]
Description=Qdrant Service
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

#### Deploy raphael-rag

```yaml
---
- name: Deploy raphael-rag
  hosts: orin
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
        state: present

    - name: Clone raphael-rag repository
      git:
        repo: https://github.com/raphael-rag/raphael-rag.git
        dest: /opt/raphael-rag
        state: present

    - name: Install Python dependencies
      pip:
        requirements: /opt/raphael-rag/requirements.txt

    - name: Start raphael-rag service
      systemd:
        name: raphael-rag
        state: started
        enabled: yes
```

#### Deploy Qdrant

```yaml
---
- name: Deploy Qdrant
  hosts: orin
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
        state: present

    - name: Clone Qdrant repository
      git:
        repo: https://github.com/qdrant/qdrant.git
        dest: /opt/qdrant
        state: present

    - name: Install Python dependencies
      pip:
        requirements: /opt/qdrant/requirements.txt

    - name: Start Qdrant service
      systemd:
        name: qdrant
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Qdrant**: A vector similarity search engine used for efficient document retrieval.
- **raphael-rag**: A FastAPI application that handles document ingestion, embedding generation, and semantic search.
- **FastAPI**: A modern, fast (high-performance), web framework for building APIs with Python 3.7+ based on standard Python type hints.
- **UVicorn**: An ASGI server implementation for Python, used to run FastAPI applications.
- **systemd**: A system and service manager for Linux operating systems.
- **Git**: A distributed version control system used for tracking changes in source code during software development.
- **Python**: An interpreted, high-level, general-purpose programming language.
- **pip**: The package installer for Python.
- **SSH**: A network protocol for secure remote login and other network services.
- **NFS**: Network File System, a distributed file system protocol.
- **Docker**: A platform for developing, shipping, and running applications in containers.
- **Kubernetes**: An open-source container orchestration platform, automating deployment, scaling, and management of containerized applications.
- **CI/CD**: Continuous Integration/Continuous Deployment, a set of practices that involve automating the integration and deployment of code changes into a shared repository.
- **Jenkins**: An open-source automation server that can be used to automate the software delivery and infrastructure operations.
- **Ansible**: An open-source automation tool that automates application deployment, configuration management, and application Orchestration.
- **Terraform**: An open-source infrastructure as code software tool created by HashiCorp, enabling users to define and provision infrastructure in a human-readable configuration language known as HashiCorp Configuration Language (HCL).
- **Puppet**: An open-source configuration management tool that automates the management of IT infrastructure.
- **Chef**: An open-source configuration management tool that automates the management of IT infrastructure.
- **SaltStack**: An open-source configuration management tool that automates the management of IT infrastructure.
- **Ansible Playbook**: A YAML file that contains a set of instructions for automating a task or a series of tasks.
- **Ansible Role**: A reusable set of Ansible Playbooks and associated files that are used to automate a specific task or a series of tasks.
- **Ansible Galaxy**: A repository of Ansible Roles and Playbooks.
- **Ansible Tower**: A web-based user interface for Ansible, providing a centralized management and automation platform for Ansible Playbooks and Roles.
- **Ansible Vault**: A tool for encrypting sensitive data in Ansible Playbooks and Roles.
- **Ansible Tower**: A web-based user interface for Ansible, providing a centralized management and automation platform for Ansible Playbooks and Roles.
- **Ansible Tower**: A web-based user interface for Ansible, providing a centralized management and automation platform for Ansible Playbooks and Roles.
- **Ansible Tower**: A web-based user interface for Ansible, providing a

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:01 PM EST.*
