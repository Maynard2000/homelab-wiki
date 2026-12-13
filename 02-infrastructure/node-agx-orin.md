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

1. **Qdrant**: A vector database used for efficient similarity search and clustering of dense vectors. It runs on port `6333`.
2. **Raphaël-RAG**: A knowledge retrieval API built on top of Qdrant. It runs on port `8002`.
3. **Llama-Server**: A server for hosting and serving language models. It runs on port `8080`.

### Components

- **Qwen4-35B-A3B**: A large language model used for deep reasoning tasks.
- **RAG Pipeline**: Combines Qdrant and raphaël-rag to provide a knowledge-retrieval backend.
- **Vision Inference**: Future planned role for handling vision-related inference tasks.
- **ML Offload**: Future planned role for offloading machine learning tasks to the Jetson.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

| Service | Port | Description |
|---|---|---|
| Qdrant | 6333 | Vector database service |
| Raphaël-RAG | 8002 | Knowledge retrieval API |
| Llama-Server | 8080 | Language model server |

### systemd Services

- **qdrant.service**: Manages the Qdrant service.
- **raphaël-rag.service**: Manages the raphaël-rag service.
- **llama-server.service**: Manages the Llama-Server service.

### Playbooks

- **setup-agx-orin.yml**: Ansible playbook for setting up the `agx-orin` node, including static IP configuration, package installation, and service setup.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NVIDIA Jetson AGX Orin Developer Kit**: A powerful AI development platform based on the NVIDIA Jetson AGX Orin SoC.
- **ARM64 (aarch64)**: A 64-bit ARM architecture used in many modern devices, including the Jetson AGX Orin.
- **NVIDIA Jetson AGX Orin**: The specific SoC (System on Chip) used in the Jetson AGX Orin Developer Kit.
- **Orin (nvgpu)**: The GPU accelerator integrated into the Jetson AGX Orin SoC.
- **systemd**: A system and service manager for Linux operating systems.
- **Docker**: A platform for developing, shipping, and running applications in containers.
- **Qdrant**: A vector database used for efficient similarity search and clustering of dense vectors.
- **Raphaël-RAG**: A knowledge retrieval API built on top of Qdrant.
- **Llama-Server**: A server for hosting and serving language models.
- **Vision Inference**: The process of using machine learning models to interpret and understand visual data.
- **ML Offload**: The process of transferring machine learning tasks from a high-performance computing system to a lower-power device.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:12 PM EST.*
