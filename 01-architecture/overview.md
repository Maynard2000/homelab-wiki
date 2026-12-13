# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab employs a **3-tier asymmetric inference architecture** to efficiently distribute AI inference tasks across different hardware resources. This architecture ensures that each tier is specialized based on its hardware capabilities, thereby optimizing performance and resource utilization. The core design principle is **VRAM isolation**, where each tier runs a model sized to its hardware's memory envelope, and a **control plane** (the `lab-runner`) routes requests to the appropriate tier based on task complexity.

| Tier | Role | Model | Hardware |
|------|------|-------|----------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.116`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.103`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.128`) |

The architecture is **asymmetric** because no single node can serve all workloads. The Jetson AGX Orin (30 GB unified memory) handles the largest model, the GTX 1080 Ti desktop handles mid-range coding tasks, and the Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and allows each node to specialize.

The control plane — `lab-runner` — sits logically on `ai-master` (`192.168.1.102`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector database.

## Configuration & Components

### Inventory Management

The inventory is managed using `inventory.json` and `profile_infra.yaml`. These files define the hardware and software configurations of each node in the homelab.

- **inventory.json**: Contains a list of nodes with their IP addresses, hardware specifications, and roles.
- **profile_infra.yaml**: Defines the roles, services, and configurations for each node.

### Configuration Files

The `config.py` file contains environment variables and configuration settings for the AI inference system.

- **LLM_HOST**: The host address of the language model server.
- **LLM_PORT**: The port number of the language model server.
- **MODEL**: The default model to use.
- **ORIN_NANO_MODEL**: The model file path for the Jetson Orin Nano.
- **Z170N_MODEL**: The model file path for the GTX 1080 Ti.
- **ORIN_MODEL**: The model file path for the Jetson AGX Orin.
- **ORIN_HOST**: The host address of the Jetson AGX Orin.
- **ORIN_NANO_HOST**: The host address of the Jetson Orin Nano.
- **ROUTER_URL**: The URL of the router triage service.
- **ORIN_LLM_URL**: The URL of the language model service on the Jetson AGX Orin.
- **VISION_URL**: The URL of the vision model service.
- **STT_URL**: The URL of the speech-to-text service.
- **TTS_URL**: The URL of the text-to-speech service.
- **RAG_URL**: The URL of the RAG pipeline service.
- **SSH_USER**: The SSH username for accessing nodes.
- **SSH_KEY_PATH**: The path to the SSH key for accessing nodes.
- **PXE_HOST**: The host address for PXE booting.
- **PXE_HTTP_PORT**: The port number for PXE HTTP server.
- **MAPPER_URL**: The URL of the mapper service.
- **Z170N_LLM_URL**: The URL of the language model service on the GTX 1080 Ti.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **8002**: RAG pipeline service on `agx-orin`.
- **8080**: Language model service on `orin-nano` and `maynard-Z170N-Gaming-5`.
- **8085**: Router triage service on `ai-master`.
- **8082**: Vision model service on `agx-orin`.
- **8001**: Speech-to-text service on `orin-nano`.
- **8880**: Text-to-speech service on `orin-nano`.

### systemd Services

- **qdrant.service**: Runs the Qdrant vector database on `agx-orin`.
- **raphael-rag.service**: Runs the RAG pipeline service on `agx-orin`.
- **llama-server.service**: Runs the language model server on `orin-nano` and `maynard-Z170N-Gaming-5`.

### Playbooks

The homelab uses Ansible playbooks for deployment and configuration management.

- **deploy.yml**: Deploys the necessary software and services on each node.
- **configure.yml**: Configures the environment variables and settings for each node.
- **network.yml**: Configures the network settings for each node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM**: Video RAM, a type of memory used by graphics processing units (GPUs) to store data and images.
- **Qdrant**: An open-source vector database designed for efficient similarity search and clustering of dense vectors.
- **RAG**: Retrieval-Augmented Generation, a technique that combines the strengths of retrieval-based and generation-based models to improve performance.
- **Jetson AGX Orin**: A high-performance single-board computer designed for AI and machine learning applications.
- **GTX 1080 Ti**: A high-end graphics processing unit (GPU) designed for gaming and professional applications.
- **Intel i5-8500T**: A dual-core processor designed for desktop and mobile computing.
- **systemd**: A system and service manager for Linux operating systems.

This architecture and configuration provide a scalable and efficient solution for deploying AI inference tasks in a homelab environment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:13 PM EST.*
