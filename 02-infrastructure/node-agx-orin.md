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
2. **Raphael-RAG**: A knowledge retrieval API built on top of Qdrant. It runs on port `8002`.
3. **Llama-Server**: A server for running the Qwen4-35B-A3B model. It runs on port `8080`.

### Components

- **Qwen4-35B-A3B**: A large language model used for deep reasoning tasks.
- **RAG Pipeline**: Combines Qdrant and raphael-rag to provide a knowledge retrieval backend.
- **Vision Inference**: Future planned role to leverage the Jetson's camera interfaces for vision tasks.
- **ML Offload**: Future planned role to offload machine learning tasks to the Jetson's powerful GPU.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

| Service | Port | Description |
|---|---|---|
| Qdrant | 6333 | Vector database service |
| Raphael-RAG | 8002 | Knowledge retrieval API |
| Llama-Server | 8080 | Large language model server |

### systemd

Systemd units for the services are defined in the `/etc/systemd/system/` directory:

- `qdrant.service`
- `raphael-rag.service`
- `llama-server.service`

### Playbooks

Ansible playbooks are used for configuring the node:

- `setup-agx-orin.yml`: Baseline configuration for the Jetson AGX Orin, including network settings, package installation, and service configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NVIDIA Jetson AGX Orin Developer Kit**: A powerful ARM-based development platform for AI and machine learning applications.
- **aarch64**: ARM64 architecture, a 64-bit version of the ARM instruction set.
- **systemd**: A system and service manager for Linux operating systems.
- **Docker**: An open-source platform for developing, shipping, and running applications in containers.
- **Qwen4-35B-A3B**: A large language model used for deep reasoning tasks.
- **RAG Pipeline**: A combination of Qdrant and raphael-rag for efficient knowledge retrieval.
- **Vision Inference**: The process of using AI to interpret and understand visual information.
- **ML Offload**: The process of transferring machine learning tasks to a more powerful device or platform for processing.

---
*Curated by Raphael from Git + RAG on 2026-12-13 09:32 PM EST.*
