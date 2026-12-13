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
2. **Raphael-RAG**: An API for the RAG pipeline, which combines a vector store with a retrieval-augmented generation model. It runs on port `8002`.
3. **Llama-Server**: A server for the LLaMA model, likely used for language generation tasks. It runs on port `8080`.

### Components

- **Qwen4-35B-A3B**: A large language model running on the GPU, capable of handling complex reasoning tasks.
- **RAG Pipeline**: A system that combines a vector store with a retrieval-augmented generation model, enabling efficient and context-aware text generation.
- **Vision Inference**: Future planned role to leverage the Jetson's camera interfaces for real-time image recognition and analysis.
- **ML Offload**: Future planned role to offload machine learning tasks to the Jetson, freeing up the x86 node for other tasks.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Qdrant**: Port `6333`
- **Raphael-RAG**: Port `8002`
- **Llama-Server**: Port `8080`

### systemd Services

- **qdrant.service**
- **raphael-rag.service**
- **llama-server.service**

### Playbooks

- **setup-agx-orin.yml**: A playbook to configure the `agx-orin` node with static IP, update packages, and install necessary software.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NVIDIA Jetson AGX Orin Developer Kit**: A powerful ARM-based development platform for AI and machine learning applications.
- **aarch64**: A 64-bit ARM architecture, commonly used in embedded systems and mobile devices.
- **NVIDIA Jetson AGX Orin**: The specific model of the Jetson AGX Orin Developer Kit.
- **Orin (nvgpu)**: The GPU accelerator integrated into the Jetson AGX Orin.
- **systemd**: A system and service manager for Linux operating systems.
- **Docker**: A platform that uses OS-level virtualization to package and run applications in software containers.
- **Qdrant**: A vector database for efficient similarity search and clustering.
- **RAG Pipeline**: A system combining a vector store with a retrieval-augmented generation model for context-aware text generation.
- **LLaMA**: A large language model used for various natural language processing tasks.
- **Vision Inference**: The process of using machine learning models to interpret and understand visual data.
- **ML Offload**: The process of transferring machine learning tasks to a more powerful device or platform to free up resources on the primary device.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:32 PM EST.*
