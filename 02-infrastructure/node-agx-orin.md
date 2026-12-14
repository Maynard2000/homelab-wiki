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

1. **Qdrant**: A vector search engine, accessible via port `6333`.
2. **Raphaël-RAG**: A knowledge retrieval API, accessible via port `8002`.
3. **Llama-Server**: A language model server, accessible via port `8080`.

### Components

- **Qwen4-35B-A3B**: A large language model running on the node.
- **RAG Pipeline**: Integrates Qdrant and raphaël-rag for efficient knowledge retrieval and inference.
- **Vision Inference**: Future planned role to leverage the Jetson's camera interfaces for image recognition.
- **ML Offload**: Future planned role to offload machine learning tasks to the Jetson's powerful GPU.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Qdrant**: Port `6333`
- **Raphaël-RAG**: Port `8002`
- **Llama-Server**: Port `8080`

### systemd Services

- **qdrant.service**
- **raphaël-rag.service**
- **llama-server.service**

### Playbooks

- **setup-agx-orin.yml**: Configures the node with static IP, updates packages, installs necessary tools, and sets up network interfaces.
- **profile_infra.yaml**: Manages the node's configuration and services, ensuring they match the defined roles and states.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NVIDIA Jetson AGX Orin Developer Kit**: A powerful ARM-based development kit for AI and machine learning applications.
- **aarch64**: A 64-bit ARM architecture.
- **NVIDIA Jetson AGX Orin**: The specific model of the Jetson AGX Orin Developer Kit.
- **Orin (nvgpu)**: The integrated GPU accelerator in the Jetson AGX Orin.
- **systemd**: A system and service manager for Linux operating systems.
- **Docker**: An open-source platform for developing, shipping, and running applications in containers.
- **Qwen4-35B-A3B**: A large language model designed for deep reasoning tasks.
- **RAG Pipeline**: A system combining a vector store (Qdrant) and a retrieval API (raphaël-rag) for efficient knowledge retrieval and inference.
- **Vision Inference**: The process of using machine learning models to interpret and understand visual data.
- **ML Offload**: The transfer of machine learning tasks from a CPU to a GPU or other hardware accelerator for faster processing.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:00 PM EST.*
