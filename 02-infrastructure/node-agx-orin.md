# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG pipeline** (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

### Hardware Summary

| Spec | Value |
|---|---|
| Model | NVIDIA Jetson AGX Orin Developer Kit |
| Architecture | aarch64 |
| SoC | NVIDIA Jetson AGX Orin |
| Accelerator | Orin (nvgpu) |
| Init system | systemd |
| Container runtime | Docker |

### Role Assignments

| Category | Roles |
|---|---|
| Active (defined) | tier-2-deep-strategist, edge-ai-worker |
| Detected (live) | tier-2-deep-strategist, edge-ai-worker |
| Future (planned) | vision-inference, ml-offload |

No drift exists between defined and detected state — the node matches its intended configuration exactly.

## Configuration & Components

### Services

Three services run persistently on `agx-orin`, all enabled and running:

1. **Qdrant**: A vector database service running on port `6333`.
2. **Raphaël-RAG**: An API service for knowledge retrieval, running on port `8002`.
3. **Llama-Server**: A model server for the Qwen4-35B-A3B model, running on port `8080`.

### Components

- **Qwen4-35B-A3B**: A large language model used for deep reasoning tasks.
- **Qdrant**: A vector database used for efficient retrieval of knowledge.
- **Raphaël-RAG**: An API service that integrates Qdrant for knowledge retrieval.
- **Llama-Server**: A model server for hosting and serving the Qwen4-35B-A3B model.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Qdrant**: Port `6333`
- **Raphaël-RAG**: Port `8002`
- **Llama-Server**: Port `8080`

### systemd Services

Each service is managed by a systemd service unit file:

- **qdrant.service**
- **raphael-rag.service**
- **llama-server.service**

### Playbooks

The deployment and configuration of `agx-orin` are managed using Ansible playbooks:

- **setup-agx-orin.yml**: Configures the base system, sets up networking, installs necessary packages, and configures the environment.
- **profile_infra.yaml**: Defines the inventory and configuration for the node, including roles and services.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NVIDIA Jetson AGX Orin Developer Kit**: A powerful ARM-based development kit for edge AI and machine learning.
- **aarch64**: ARM64 architecture, used by the Jetson AGX Orin.
- **systemd**: A system and service manager for Linux operating systems.
- **Docker**: An open-source platform for developing, shipping, and running applications in containers.
- **Qwen4-35B-A3B**: A large language model for deep reasoning tasks.
- **Qdrant**: A vector database for efficient knowledge retrieval.
- **Raphaël-RAG**: An API service that integrates Qdrant for knowledge retrieval.
- **Llama-Server**: A model server for hosting and serving machine learning models.
- **Ansible**: An open-source automation tool for configuration management, application deployment, and task automation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:53 PM EST.*
