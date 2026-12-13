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
2. **Raphaël-RAG**: A knowledge retrieval API built on top of Qdrant. It runs on port `8002`.
3. **Llama-Server**: A server for hosting and serving the Qwen4-35B-A3B model. It runs on port `8080`.

### Components

- **Qwen4-35B-A3B**: A large language model designed for deep reasoning tasks, running on the Orin GPU.
- **RAG Pipeline**: Combines Qdrant and raphaël-rag to provide a comprehensive knowledge retrieval and inference system.
- **Vision Inference**: Future planned role to leverage the Jetson's camera interfaces for vision tasks.
- **ML Offload**: Future planned role to offload machine learning tasks to the Jetson for better performance and efficiency.

## Deployment/Wiring

### Ports

| Service | Port | Unit |
|---|---|---|
| Qdrant | 6333 | qdrant.service |
| Raphaël-RAG | 8002 | raphael-rag.service |
| Llama-Server | 8080 | llama-server.service |

### Systemd

Systemd units for each service are defined in `/etc/systemd/system/`:

- `qdrant.service`
- `raphael-rag.service`
- `llama-server.service`

### Playbooks

Ansible playbooks are used for deployment and configuration:

- `setup-agx-orin.yml`: Baseline configuration for the Jetson AGX Orin, including static IP setup, package installation, and service configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NVIDIA Jetson AGX Orin Developer Kit**: A powerful ARM-based development kit for AI and machine learning applications.
- **aarch64**: ARM64 architecture, used by the Jetson AGX Orin.
- **systemd**: A system and service manager for Linux operating systems.
- **Docker**: An open-source platform for developing, shipping, and running applications in containers.
- **Qwen4-35B-A3B**: A large language model for deep reasoning tasks.
- **RAG Pipeline**: A system combining Qdrant and raphaël-rag for knowledge retrieval and inference.
- **Vision Inference**: The process of interpreting and understanding visual data.
- **ML Offload**: The process of transferring machine learning tasks to a more powerful device for better performance.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:31 PM EST.*
