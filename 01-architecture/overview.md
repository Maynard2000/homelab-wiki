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

The inventory is managed using `inventory.json`, which details the hardware and software configuration of each node in the homelab. This file is used by the infrastructure as code (IAC) repository to provision and manage the nodes.

### Profile Infrastructure

The `profile_infra.yaml` file defines the roles, services, and hardware specifications for each node. This file is used by the IAC repository to ensure that each node is configured correctly.

### Configuration Script

The `config.py` script is used to set environment variables and configure the AI inference system. This script is used by the `lab-runner` to route requests to the appropriate inference backend.

## Deployment/Wiring

### Ports

- **Tier-0 (orin-nano)**: 8080 (LLM Server)
- **Tier-1 (maynard-Z170N-Gaming-5)**: 8080 (LLM Server)
- **Tier-2 (agx-orin)**: 8002 (RAG Pipeline), 8080 (LLM Server)

### Systemd Services

- **qdrant.service**: Runs the Qdrant vector database on `agx-orin`.
- **raphael-rag.service**: Runs the RAG pipeline on `agx-orin`.
- **llama-server.service**: Runs the LLaMA server on `orin-nano` and `maynard-Z170N-Gaming-5`.

### Playbooks

The IAC repository contains playbooks for provisioning and configuring the nodes. These playbooks are written in Ansible and are executed using the `ansible-playbook` command.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM**: Video RAM, a type of RAM used by graphics processing units (GPUs) to store data for rendering.
- **Qdrant**: An open-source vector database that allows for efficient similarity search and retrieval of data.
- **RAG**: Retrieval-Augmented Generation, a technique that combines the strengths of retrieval-based and generation-based models to improve performance.
- **LLM**: Large Language Model, a type of deep learning model that has been trained on a large corpus of text to understand and generate human-like text.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:32 AM EST.*
