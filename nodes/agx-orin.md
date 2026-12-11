# Node Deep-Dive: agx-orin

## Overview

The **NVIDIA Jetson AGX Orin Developer Kit** (`agx-orin` at `192.168.1.128`) is a tier-2 edge AI node in the homelab, serving as a deep-strategist and edge-ai-worker. It runs three core services—LLM inference, vector storage, and a RAG pipeline—on ARM64 hardware with CUDA-accelerated GPU inference. The node is fully managed via Ansible playbooks from the control plane and is currently active with zero configuration drift.

---

## Hardware Specifications

| Component | Detail |
|-----------|--------|
| **Model** | NVIDIA Jetson AGX Orin Developer Kit |
| **Architecture** | aarch64 (ARM64) |
| **CPU** | 12× Cortex-A78AE @ 2201.6 MHz |
| **GPU/Accelerator** | Orin (nvgpu), driver 540.4.0 |
| **Storage** | 59.3 GB eMMC + 119.2 GB NVMe (Fanxiang S501) |
| **Network** | `eno1` — 1000 Mb/s Ethernet |
| **Wireless** | Realtek RTL8822CE 802.11ac (down) |
| **BIOS** | 36.4.7-gcid-42132812 (2025-09-18) |
| **Node** | `agx-orin` (`192.168.1.128`) |

---

## Roles

| State | Roles |
|-------|-------|
| **Defined (intent)** | `tier-2-deep-strategist`, `edge-ai-worker` |
| **Detected (reality)** | `tier-2-deep-strategist`, `edge-ai-worker` |
| **Future (planned)** | `vision-inference`, `ml-offload` |

No drift exists between defined and detected roles — the node is operating exactly as intended.

---

## Services Running on agx-orin

Three systemd services are defined, enabled, and confirmed running:

| Service | Port | Unit | Status |
|---------|------|------|--------|
| **llama-server** | 8080 | `llama-server.service` | running |
| **qdrant** | 6333 | `qdrant.service` | running |
| **raphael-rag** | 8002 | `raphael-rag.service` | running |

**What each service does:**

- **llama-server** — Runs the primary LLM inference workload using llama.
- **qdrant** — Provides a vector storage and similarity search service.
- **raphael-rag** — Implements a Retrieval-Augmented Generation pipeline for enhanced language understanding and generation.

## RAG Knowledge Hits

The RAG pipeline is a critical component for handling complex queries and generating responses. It combines retrieval and generation techniques to provide more accurate and contextually relevant results.

## Deployment and Wiring Together

### Ports

- **llama-server**: Listens on port 8080 for incoming LLM inference requests.
- **qdrant**: Listens on port 6333 for vector storage and similarity search operations.
- **raphael-rag**: Listens on port 8002 for RAG pipeline requests.

### Systemd Units

Each service is managed by a systemd unit file:

- **llama-server.service**: Manages the LLM inference server.
- **qdrant.service**: Manages the vector storage and similarity search service.
- **raphael-rag.service**: Manages the RAG pipeline service.

### Playbooks

Ansible playbooks are used to deploy and configure the services:

- **setup-agx-orin.yml**: Configures the basic system settings, installs dependencies, and sets up network interfaces.
- **profile_infra.yaml**: Defines the inventory and roles for the node, including the services to be deployed.

### Data Flows

1. **llama-server**: Receives inference requests, processes them using the LLM model, and returns the results.
2. **qdrant**: Stores vectors and handles similarity searches, providing data for the RAG pipeline.
3. **raphael-rag**: Uses the vectors from Qdrant and the LLM inference from llama-server to generate responses to queries.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM**: Large Language Model — A type of deep learning model designed to understand and generate human-like text.
- **Qdrant**: A vector database that allows for efficient similarity search and retrieval.
- **RAG**: Retrieval-Augmented Generation — A technique that combines retrieval and generation to improve the quality and relevance of generated responses.
- **CUDA**: Compute Unified Device Architecture — A parallel computing platform and application programming interface (API) model created by NVIDIA.
- **GPU**: Graphics Processing Unit — A specialized processor designed to perform many calculations in parallel, making it ideal for tasks like machine learning inference.
- **Ansible**: A configuration management and automation tool that simplifies the deployment and management of infrastructure.
- **systemd**: A system and service manager for Linux operating systems.
- **inventory**: A list of resources and their properties that Ansible uses to manage them.
- **roles**: A way to organize and reuse Ansible playbooks and roles.
- **services**: Applications or processes that run on a system and provide specific functionality.

These components work together to create a robust and efficient edge AI node capable of handling complex inference tasks and providing intelligent responses.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:32 AM EST.*
