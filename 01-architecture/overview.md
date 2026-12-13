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
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333, also on `agx-orin`).

## Configuration & Components

### Inference Backends

Each tier runs a specialized inference backend tailored to its hardware capabilities:

- **Tier-0 (`orin-nano`)**: Runs Qwen2.5-3B-Instruct, a smaller model suitable for lightweight tasks.
- **Tier-1 (`maynard-Z170N-Gaming-5`)**: Runs Qwen2.5-Coder-7B, a mid-sized model for coding tasks.
- **Tier-2 (`agx-orin`)**: Runs Qwen4-35B-A3B, a large model for complex tasks.

### Control Plane Components

The control plane consists of several components that manage and route requests:

- **`lab-runner`**: Orchestrates the entire system, including capability gating, router triage, history budget management, and the RAG pipeline.
- **`capability_gate.py`**: Determines if a request requires escalation to a higher-tier model.
- **`router_triage.py`**: Classifies incoming prompts and dispatches them to the appropriate inference backend.
- **`history_budget.py`**: Manages the context window allocation across tiers to ensure efficient resource usage.
- **`raphael-rag`**: A pipeline that retrieves relevant context from a Qdrant vector store, enhancing the model's performance by providing contextual information.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Tier-0 (`orin-nano`)**: Exposes port 8080 for the inference backend.
- **Tier-1 (`maynard-Z170N-Gaming-5`)**: Exposes port 8080 for the inference backend.
- **Tier-2 (`agx-orin`)**: Exposes ports 6333 and 8002. Port 6333 is for the Qdrant vector store, and port 8002 is for the RAG pipeline.
- **`ai-master`**: Exposes ports 8085 for router triage and 8003 for the mapper.

### systemd Services

Each node runs several systemd services to manage its components:

- **Tier-0 (`orin-nano`)**:
  - `llama-server.service`: Manages the Qwen2.5-3B-Instruct model.
- **Tier-1 (`maynard-Z170N-Gaming-5`)**:
  - `llama-server.service`: Manages the Qwen2.5-Coder-7B model.
- **Tier-2 (`agx-orin`)**:
  - `qdrant.service`: Manages the Qdrant vector store.
  - `raphael-rag.service`: Manages the RAG pipeline.
  - `llama-server.service`: Manages the Qwen4-35B-A3B model.
- **`ai-master`**:
  - `router-triage.service`: Manages the router triage component.
  - `history-budget.service`: Manages the history budget component.
  - `mapper.service`: Manages the mapper component.

### Playbooks

Playbooks are used to automate the deployment and configuration of the homelab:

- **`deploy.yml`**: Deploys the entire homelab, including all nodes and their respective services.
- **`configure.yml`**: Configures each node with its specific hardware and software settings.
- **`update.yml`**: Updates the homelab to the latest versions of software and models.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM**: Video RAM, a type of memory used by graphics processing units (GPUs) to store data.
- **Qwen**: A family of AI models developed by Alibaba Cloud.
- **RAG**: Retrieval-Augmented Generation, a technique that combines retrieval-based and generation-based models to improve performance.
- **Qdrant**: A vector database that stores and retrieves vectors efficiently, often used in applications requiring similarity search.
- **systemd**: A system and service manager for Linux operating systems, used to manage the startup and running of services.

This architecture and configuration ensure that the homelab can efficiently handle a wide range of AI inference tasks across different hardware resources, providing optimal performance and resource utilization.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:15 AM EST.*
