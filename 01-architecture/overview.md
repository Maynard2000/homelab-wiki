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
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant database.

## Configuration & Components

### Inventory Management

The inventory is managed using `inventory.json`, which details each node's configuration and status. This file is used by the Infrastructure as Code (IaC) repository to provision and manage resources.

### Profile Configuration

The `profile_infra.yaml` file defines the configuration for each node, including hardware specifications, roles, and services. This file is used by the IaC repository to ensure that each node is provisioned with the correct resources and services.

### Configuration Script

The `config.py` script loads environment variables and sets up configuration parameters for the AI inference system. This script is used by the control plane to route requests to the appropriate inference backend.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **Tier-0 (orin-nano)**: 8080 (LLM)
- **Tier-1 (maynard-Z170N-Gaming-5)**: 8080 (LLM)
- **Tier-2 (agx-orin)**: 8002 (RAG), 8080 (LLM)

### Systemd Services

- `qdrant.service`: Runs the Qdrant vector database.
- `raphael-rag.service`: Runs the RAG pipeline.
- `llama-server.service`: Runs the LLaMA language model server.

### Playbooks

The deployment is managed using Ansible playbooks, which automate the provisioning and configuration of each node. The playbooks are stored in the `~/homelab-iac` repository and are executed using the `ansible-playbook` command.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM**: Video RAM, used for storing graphics data and temporary data during rendering.
- **Qdrant**: An open-source vector database that stores and retrieves vectors efficiently.
- **RAG**: Retrieval-Augmented Generation, a technique that combines retrieval-based and generative models to improve performance.
- **LLM**: Large Language Model, a type of deep learning model that has been trained on a large corpus of text to understand and generate human-like text.
- **PXE**: Preboot Execution Environment, a network boot protocol that allows a computer to boot from a network instead of a local hard drive.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:12 PM EST.*
