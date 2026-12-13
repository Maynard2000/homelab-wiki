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

1. **Qdrant**: A vector database service running on port 6333.
2. **Raphael-RAG API**: A knowledge retrieval API running on port 8002.
3. **Llama-Server**: A language model server running on port 8080.

### Components

- **Qwen4-35B-A3B**: A large language model used for deep reasoning tasks.
- **RAG Pipeline**: A system combining Qdrant and raphael-rag API for knowledge retrieval and inference.
- **Vision Inference**: Future planned role to leverage the Jetson's camera interfaces for vision tasks.
- **ML Offload**: Future planned role to offload machine learning tasks to the Jetson for better performance.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **6333**: Qdrant vector database service.
- **8002**: Raphael-RAG API for knowledge retrieval.
- **8080**: Llama-Server for language model inference.

### systemd Services

- **qdrant.service**: Manages the Qdrant vector database service.
- **raphael-rag.service**: Manages the Raphael-RAG API service.
- **llama-server.service**: Manages the Llama-Server language model service.

### Playbooks

- **setup-agx-orin.yml**: Ansible playbook for baseline configuration of the `agx-orin` node, including network setup, package installation, and service configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NVIDIA Jetson AGX Orin Developer Kit**: A powerful ARM-based development kit from NVIDIA designed for AI and machine learning applications.
- **aarch64**: ARM64 architecture, a 64-bit version of the ARM architecture.
- **NVIDIA Jetson AGX Orin**: The specific model of the Jetson AGX Orin Developer Kit.
- **Orin (nvgpu)**: The GPU accelerator integrated into the Jetson AGX Orin.
- **systemd**: A system and service manager for Linux operating systems.
- **Docker**: A containerization platform that allows applications to run in lightweight, portable containers.
- **Qdrant**: A vector database service that stores and retrieves high-dimensional vectors efficiently.
- **RAG Pipeline**: A system combining Qdrant and raphael-rag API for knowledge retrieval and inference.
- **Vision Inference**: The process of using machine learning models to interpret and understand visual data.
- **ML Offload**: The process of transferring machine learning tasks to a more powerful device for better performance.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:28 AM EST.*
