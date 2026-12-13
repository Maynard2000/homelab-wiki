# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab employs a **3-tier asymmetric inference architecture** to efficiently distribute AI inference tasks across different hardware resources. This architecture ensures that each tier is specialized based on its hardware capabilities, thereby optimizing performance and resource utilization. The core design principle is **VRAM isolation**, where each tier runs a model sized to its hardware's memory envelope, and a **control plane** (the `lab-runner`) routes requests to the appropriate tier based on task complexity.

| Tier | Role | Model | Hardware |
|------|------|-------|----------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.116`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.103`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.128`) |

The architecture is **asymmetric** because no single node can serve all workloads. The Jetson AGX Orin (30 GB unified memory) handles the largest model, the GTX 1080 Ti desktop handles mid-range coding tasks, and the Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and allows each node to specialize.

The control plane — `lab-runner` — sits logically on `ai-master` (`192.168.1.102`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector database.

## Configuration & Components

### Inventory Management

The inventory is managed using a JSON file (`inventory.json`) which details the configuration of each node in the homelab. This file is used by the infrastructure as code (IaC) repository to manage and deploy services across the nodes.

### Configuration Files

#### `profile_infra.yaml`

This YAML file defines the configuration for each node, including hardware specifications, roles, and services. It is used by the IaC repository to ensure that each node is correctly configured and provisioned.

#### `config.py`

This Python script loads configuration settings from environment variables and provides a centralized location for accessing these settings. It includes details about the models, hosts, and URLs for each inference tier.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Tier-0 (`orin-nano`)**: Port 8080 for Qwen2.5-3B-Instruct model.
- **Tier-1 (`maynard-Z170N-Gaming-5`)**: Port 8080 for Qwen2.5-Coder-7B model.
- **Tier-2 (`agx-orin`)**: Port 8002 for RAG pipeline, Port 8080 for Qwen4-35B-A3B model.

### systemd Services

Each node runs several systemd services to manage its components. For example, the `agx-orin` node runs services for Qdrant, RAG pipeline, and LLaMA server.

### Playbooks

Playbooks are used to automate the deployment and configuration of services across the nodes. These playbooks are stored in the IaC repository and are executed using Ansible or another automation tool.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM**: Video RAM, a type of memory used in graphics processing units (GPUs) to store images and other graphical data.
- **Qwen**: A family of AI models developed by Alibaba Cloud.
- **RAG**: Retrieval-Augmented Generation, a technique that combines retrieval-based and generation-based approaches to improve the quality of generated text.
- **Qdrant**: An open-source vector database that allows for efficient storage and retrieval of high-dimensional vectors.
- **systemd**: A system and service manager for Linux operating systems, used to manage the startup and running of services on the system.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:19 PM EST.*
