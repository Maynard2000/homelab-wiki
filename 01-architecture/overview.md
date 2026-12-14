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

### Configuration Files

#### `inventory.json`
This file defines the inventory of nodes in the homelab. Each node has details such as hostname, IP, OS, architecture, hardware, RAM, GPU, and Docker status.

#### `profile_infra.yaml`
This file defines the infrastructure profile for each node. It includes roles, services, and their states.

#### `config.py`
This file contains configuration settings for the AI inference system. It includes details such as model paths, URLs, and SSH credentials.

### Components

- **Tier-0 (Fast Triage)**: Runs on `orin-nano` with Qwen2.5-3B-Instruct model. Handles lightweight tasks.
- **Tier-1 (Fast Tactician)**: Runs on `maynard-Z170N-Gaming-5` with Qwen2.5-Coder-7B model. Handles mid-range tasks.
- **Tier-2 (Deep Strategist)**: Runs on `agx-orin` with Qwen4-35B-A3B model. Handles complex tasks.
- **Control Plane (`lab-runner`)**: Runs on `ai-master`. Orchestrates requests to the appropriate tier.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **Tier-0**: 8080 (LLM)
- **Tier-1**: 8080 (LLM)
- **Tier-2**: 8080 (LLM), 8002 (RAG)
- **Control Plane (`lab-runner`)**: 8085 (Router Triage), 8001 (STT), 8880 (TTS)

### Systemd Services

#### `lab-runner`
- **Service Name**: `lab-runner.service`
- **Description**: Orchestrates requests to the appropriate inference backend.
- **Command**: `/usr/bin/python3 /path/to/lab-runner.py`

#### `qdrant`
- **Service Name**: `qdrant.service`
- **Description**: Retrieves relevant context from a Qdrant database.
- **Command**: `/usr/bin/qdrant --port 6333`

#### `raphael-rag`
- **Service Name**: `raphael-rag.service`
- **Description**: Manages context window allocation across tiers.
- **Command**: `/usr/bin/raphael-rag --port 8002`

### Playbooks

#### `deploy.yml`
This playbook deploys the AI inference system to the homelab. It includes tasks such as installing dependencies, configuring services, and starting the control plane.

```yaml
---
- name: Deploy AI Inference System
  hosts: all
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
        state: present

    - name: Install Python packages
      pip:
        name:
          - requests
          - flask
        state: present

    - name: Start lab-runner service
      systemd:
        name: lab-runner.service
        state: started
        enabled: yes

    - name: Start qdrant service
      systemd:
        name: qdrant.service
        state: started
        enabled: yes

    - name: Start raphael-rag service
      systemd:
        name: raphael-rag.service
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM**: Video RAM, a type of RAM used in graphics processing units (GPUs) to store image data.
- **Qwen**: A family of AI models developed by Alibaba Cloud.
- **RAG**: Retrieval-Augmented Generation, a technique that combines retrieval-based and generation-based models to improve performance.
- **Qdrant**: An open-source vector search engine that can be used to store and retrieve relevant context for AI models.
- **PXE**: Preboot Execution Environment, a network boot protocol that allows a computer to boot from a network instead of a local hard drive.
- **SSH**: Secure Shell, a network protocol that provides secure encrypted communication between two computers.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:39 PM EST.*
