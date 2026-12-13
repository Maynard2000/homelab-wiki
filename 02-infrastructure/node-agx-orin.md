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

1. **Qdrant**: A vector database used for efficient similarity search and clustering of dense vectors.
   - **Port**: 6333
   - **Unit**: qdrant.service

2. **Raphael-RAG**: A knowledge retrieval API built on top of Qdrant.
   - **Port**: 8002
   - **Unit**: raphael-rag.service

3. **Llama-Server**: A server for running the Qwen4-35B-A3B model.
   - **Port**: 8080
   - **Unit**: llama-server.service

### Components

- **Qwen4-35B-A3B**: A large language model capable of handling complex reasoning tasks.
- **RAG Pipeline**: Combines Qdrant for vector storage and retrieval with raphael-rag API for efficient knowledge retrieval.
- **Vision Inference**: Future planned role to leverage Jetson's camera interfaces for vision tasks.
- **ML Offload**: Future planned role to offload machine learning tasks to the Jetson for better performance.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

| Service | Port | Description |
|---|---|---|
| Qdrant | 6333 | Vector database service |
| Raphael-RAG | 8002 | Knowledge retrieval API |
| Llama-Server | 8080 | Qwen4-35B-A3B model server |

### systemd

The services are managed by `systemd` units:

- **qdrant.service**
- **raphael-rag.service**
- **llama-server.service**

### Playbooks

The deployment is automated using Ansible playbooks:

- **setup-agx-orin.yml**: Configures the node with static IP, updates packages, installs necessary tools, and sets up CUDA environment.
- **profile_infra.yaml**: Defines the node's configuration, roles, and services.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NVIDIA Jetson AGX Orin Developer Kit**: A powerful ARM-based development kit for AI and machine learning applications.
- **aarch64**: ARM64 architecture, used in ARM-based systems.
- **systemd**: A system and service manager for Linux operating systems.
- **Docker**: An open-source platform for developing, shipping, and running applications in containers.
- **Qdrant**: A vector database for efficient similarity search and clustering.
- **RAG**: Retrieval-Augmented Generation, a framework for combining retrieval and generation models.
- **LLaMA**: Large Language Model Meta AI, a family of large language models developed by Meta AI.
- **CUDA**: Compute Unified Device Architecture, a parallel computing platform and application programming interface (API) model created by NVIDIA.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:51 AM EST.*
