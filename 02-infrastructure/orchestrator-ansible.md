# Orchestrator Ansible & Provisioning Roles

## Purpose & Architecture

The homelab's provisioning layer is driven by **Ansible**, orchestrated from the control plane node `ai-master` (`~/homelab-iac`). This repository serves as the single source of truth for infrastructure state across all cluster nodes. The architecture follows a **Cluster 3-State model**: every node is evaluated for **defined roles**, **detected roles**, and **future roles**, with drift flagged as `DRIFT` when defined and detected states diverge, or `SYNCED` when they match.

The Ansible controller on `ai-master` is intentionally **stateless** — it hosts the Raphael control plane (`raphael-web`) and the `homelab-iac` playbook repository, but does not itself serve as a target for heavy workloads. All live addresses and hardware specs resolve dynamically from two key files:

- **`inventory.json`** — maps hostnames to IP addresses and connection details.
- **`profile_infra.yaml`** — defines role slots, service assignments, and infrastructure profiles.

This dynamic resolution means no hardcoded IPs or stale references exist in playbooks. The system is designed so that **no automatic halt** ever occurs — changes require explicit Ansible playbook approval before execution.

### Node Role Slots

| Node / Role Slot | Active Hostname | Primary Responsibilities |
|:---|:---|:---|
| Control Plane | `ai-master` | Raphael control plane (`raphael-web`), Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Router (`raphael-router`), STT/TTS, Qdrant, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) |
| Tier-2 Deep Strategist | `agx-orin` | Deep reasoning, RAG mirror, vision/ML offload |

## Configuration & Components

### Inventory & Profile Files

The `inventory.json` file dynamically maps hostnames to IP addresses and connection details, ensuring that all nodes are correctly identified and configured. The `profile_infra.yaml` file defines the role slots, service assignments, and infrastructure profiles, providing a clear blueprint for the desired state of the homelab.

### Playbooks & Roles

Ansible playbooks are organized into roles, each responsible for a specific aspect of the infrastructure. For example, the `llama-server` role is responsible for deploying and configuring the GPU inference service on the `maynard-Z170N-Gaming-5` node. Playbooks are executed on the control plane node `ai-master`, and changes are reviewed and approved before deployment.

## Deployment & Wiring

### Ports & Networking

The homelab uses a combination of wired and wireless networking to ensure high availability and redundancy. The `ai-master` node is connected to the network via a wired connection, while the other nodes are connected via wireless connections. The `orin-nano` node acts as a router, forwarding traffic between the wired and wireless networks.

### Systemd & Playbooks

Ansible playbooks are executed using the `ansible-playbook` command, which is run on the control plane node `ai-master`. The playbooks are designed to be idempotent, meaning that they can be run multiple times without causing any changes to the system. The `ansible-playbook` command is run using the `systemd` service manager, ensuring that the playbooks are executed at the appropriate time.

### Playbook Playbook

The `homelab-iac` repository contains a playbook playbook, which is responsible for deploying and managing the Ansible playbooks. The playbook playbook is executed using the `ansible-playbook` command, and it is designed to be idempotent. The playbook playbook is run using the `systemd` service manager, ensuring that the playbooks are executed at the appropriate time.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible**: An open-source automation tool that automates application deployment, configuration management, and application orchestration.
- **Cluster 3-State Model**: A model that evaluates every node for defined roles, detected roles, and future roles, with drift flagged as `DRIFT` when defined and detected states diverge, or `SYNCED` when they match.
- **Inventory File**: A file that maps hostnames to IP addresses and connection details, ensuring that all nodes are correctly identified and configured.
- **Profile File**: A file that defines role slots, service assignments, and infrastructure profiles, providing a clear blueprint for the desired state of the homelab.
- **Role**: A component of an Ansible playbook that is responsible for a specific aspect of the infrastructure.
- **Playbook**: A set of instructions that tell Ansible how to configure and manage the infrastructure.
- **Systemd**: A system and service manager for Linux operating systems.
- **Idempotent**: A property of a function or operation that produces the same result every time it is called with the same input.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:30 AM EST.*
