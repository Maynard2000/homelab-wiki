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

1. **Qdrant**: A vector database for efficient similarity search and clustering of dense vectors. It runs on port `6333`.
2. **Raphaël-RAG API**: A knowledge retrieval API built on top of Qdrant. It runs on port `8002`.
3. **Llama-Server**: A server for running the Qwen4-35B-A3B model. It runs on port `8080`.

### Components

- **Qwen4-35B-A3B Model**: A large language model capable of handling complex reasoning tasks.
- **RAG Pipeline**: A system combining a vector store (Qdrant) and a retrieval API (raphael-rag) to provide knowledge retrieval capabilities.
- **Vision Inference**: Future planned role to leverage the Jetson's camera interfaces for vision tasks.
- **ML Offload**: Future planned role to offload machine learning tasks to the Jetson for better performance and efficiency.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

| Service | Port | Description |
|---|---|---|
| Qdrant | 6333 | Vector database for similarity search and clustering. |
| Raphaël-RAG API | 8002 | Knowledge retrieval API. |
| Llama-Server | 8080 | Server for running the Qwen4-35B-A3B model. |

### systemd

The services are managed using systemd units:

- **qdrant.service**
- **raphael-rag.service**
- **llama-server.service**

### Playbooks

The deployment is automated using Ansible playbooks:

- **setup-agx-orin.yml**: Configures the node with static IP, updates packages, installs necessary tools, and sets up the required services.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NVIDIA Jetson AGX Orin Developer Kit**: A powerful ARM-based platform for AI and machine learning applications.
- **ARM64 (aarch64)**: A 64-bit ARM architecture used in many modern devices.
- **NVIDIA Jetson AGX Orin**: The specific model of the Jetson AGX Orin Developer Kit.
- **Orin (nvgpu)**: The GPU accelerator integrated into the Jetson AGX Orin.
- **systemd**: A system and service manager for Linux operating systems.
- **Docker**: A platform for developing, shipping, and running applications in containers.
- **Qdrant**: A vector database for efficient similarity search and clustering.
- **Raphaël-RAG API**: A knowledge retrieval API built on top of Qdrant.
- **Llama-Server**: A server for running large language models like Qwen4-35B-A3B.
- **Vision Inference**: The process of using machine learning models to interpret and understand visual data.
- **ML Offload**: The process of transferring machine learning tasks to a more powerful device for better performance and efficiency.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:08 AM EST.*
