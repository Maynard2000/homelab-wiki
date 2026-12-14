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

The inventory is managed using `inventory.json` and `profile_infra.yaml`. These files define the hardware and software configurations of each node in the homelab.

- **inventory.json**: Contains detailed information about each node, including IP addresses, hardware specifications, and software installations.
- **profile_infra.yaml**: Defines the roles, services, and configurations for each node, ensuring that the correct software and hardware are deployed on each machine.

### Configuration Files

The configuration is managed using `config.py`, which sets environment variables and defines URLs for various services.

- **config.py**: Contains environment variables and URLs for the inference servers, router, and other services. This ensures that all components are correctly configured and can communicate with each other.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

Each node in the homelab uses specific ports for communication. These ports are defined in the `profile_infra.yaml` and `config.py` files.

- **agx-orin**: Ports 6333 (Qdrant), 8002 (RAG pipeline), 8080 (llama-server).
- **orin-nano**: Ports 8080 (llama-server).
- **maynard-Z170N-Gaming-5**: Ports 8080 (llama-server).

### systemd Services

The homelab uses `systemd` to manage services. Each service is defined in a separate unit file, and the `lab-runner` orchestrates the start and stop of these services.

- **qdrant.service**: Manages the Qdrant vector database service.
- **raphael-rag.service**: Manages the RAG pipeline service.
- **llama-server.service**: Manages the llama-server service.

### Playbooks

Playbooks are used to automate the deployment and configuration of the homelab. These playbooks are written in Ansible and are stored in the `homelab-iac` repository.

- **deploy.yml**: Deploys the necessary software and services on each node.
- **configure.yml**: Configures the environment variables and URLs for each service.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM**: Video RAM, a type of RAM used in graphics processing units (GPUs) to store image data.
- **Qdrant**: An open-source vector database that allows for efficient similarity search and retrieval of data.
- **RAG**: Retrieval-Augmented Generation, a technique that combines retrieval-based and generation-based models to improve the quality of generated text.
- **systemd**: A system and service manager for Linux operating systems, providing a system and service manager for the Linux operating system.
- **Ansible**: An open-source automation tool that automates application deployment, configuration management, and application orchestration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:21 PM EST.*
