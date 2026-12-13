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

The inventory is managed using `inventory.json` and `profile_infra.yaml`. These files define the hardware, software, and roles of each node in the homelab.

- **inventory.json**: Contains detailed information about each node, including IP address, OS, hardware, and services.
- **profile_infra.yaml**: Defines the roles and services for each node, including the Qdrant vector database and the RAG pipeline.

### Configuration Files

The configuration is managed using `config.py`, which loads environment variables and sets up the necessary URLs and paths.

- **config.py**: Defines the URLs and paths for each inference server, as well as the SSH user and key path.

### Control Plane

The control plane is managed using `lab-runner`, which orchestrates the routing and dispatching of inference requests.

- **capability_gate.py**: Determines whether a request needs escalation beyond Tier-0.
- **router_triage.py**: Classifies incoming prompts and dispatches to the correct inference backend.
- **history_budget.py**: Manages context window allocation across tiers.
- **raphael-rag**: Retrieves relevant context from a Qdrant vector database.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

The following ports are used in the homelab:

- **8002**: RAG pipeline on `agx-orin`
- **8080**: Qwen2.5-Coder-7B on `maynard-Z170N-Gaming-5`
- **8085**: Router triage on `ai-master`
- **8082**: Vision model on `agx-orin`

### systemd

The following systemd services are used in the homelab:

- **qdrant.service**: Runs the Qdrant vector database on `agx-orin`
- **raphael-rag.service**: Runs the RAG pipeline on `agx-orin`
- **llama-server.service**: Runs the LLaMA server on `maynard-Z170N-Gaming-5`

### Playbooks

The following Ansible playbooks are used to deploy and manage the homelab:

- **deploy.yml**: Deploys the necessary software and services on each node.
- **configure.yml**: Configures the necessary environment variables and paths on each node.
- **orchestrate.yml**: Orchestrates the routing and dispatching of inference requests using `lab-runner`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM**: Video RAM, a type of RAM used to store images and other graphical data.
- **Qdrant**: An open-source vector database that allows for efficient similarity search and retrieval of data.
- **RAG**: Retrieval-Augmented Generation, a technique that combines the strengths of retrieval-based and generative models to improve the quality of generated text.
- **Jetson AGX Orin**: A high-performance AI development kit based on the NVIDIA Jetson Orin SoC.
- **GTX 1080 Ti**: A high-performance graphics processing unit (GPU) based on the Pascal architecture.
- **systemd**: A system and service manager for Linux operating systems.
- **Ansible**: An automation tool that simplifies the deployment and management of infrastructure.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:34 PM EST.*
