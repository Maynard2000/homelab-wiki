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

1. **Qdrant**: A vector database for efficient similarity search and clustering.
   - **Port**: 6333
   - **Unit**: qdrant.service
   - **State**: enabled

2. **Raphael-RAG API**: An API for retrieving and managing knowledge.
   - **Port**: 8002
   - **Unit**: raphael-rag.service
   - **State**: enabled

3. **Llama Server**: A server for hosting and serving the Qwen4-35B-A3B model.
   - **Port**: 8080
   - **Unit**: llama-server.service
   - **State**: enabled

### Components

- **Qwen4-35B-A3B Model**: A large language model for deep reasoning tasks.
- **RAG Pipeline**: A system for integrating vector databases and retrieval APIs.
- **Docker**: Container runtime for managing and running services.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Qdrant**: 6333
- **Raphael-RAG API**: 8002
- **Llama Server**: 8080

### systemd

- **qdrant.service**: Manages the Qdrant vector database service.
- **raphael-rag.service**: Manages the Raphael-RAG API service.
- **llama-server.service**: Manages the Llama Server service.

### Playbooks

- **setup-agx-orin.yml**: Configures the `agx-orin` node with static IP, updates packages, installs necessary tools, and sets up network interfaces.
- **profile_infra.yaml**: Defines the inventory and configuration for the `agx-orin` node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **NVIDIA Jetson AGX Orin Developer Kit**: A powerful ARM-based development kit for AI and machine learning applications.
- **aarch64**: A 64-bit ARM architecture.
- **NVIDIA Jetson AGX Orin**: The specific model of the Jetson AGX Orin Developer Kit.
- **Orin (nvgpu)**: The GPU accelerator integrated into the Jetson AGX Orin.
- **systemd**: A system and service manager for Linux operating systems.
- **Docker**: An open-source platform for developing, shipping, and running applications in containers.
- **Qwen4-35B-A3B**: A large language model for deep reasoning tasks.
- **RAG Pipeline**: A system for integrating vector databases and retrieval APIs.
- **Qdrant**: A vector database for efficient similarity search and clustering.
- **Raphael-RAG API**: An API for retrieving and managing knowledge.
- **Llama Server**: A server for hosting and serving machine learning models.
- **static IP**: A fixed IP address assigned to a device.
- **nmcli**: A command-line tool for managing network connections in NetworkManager.
- **Ansible**: An open-source automation tool for configuration management, application deployment, and task automation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:16 PM EST.*
