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

The `inventory.json` file dynamically maps hostnames to IP addresses and connection details, ensuring that all nodes are correctly configured without hardcoding. The `profile_infra.yaml` file defines the role slots, service assignments, and infrastructure profiles, allowing for flexible and scalable provisioning.

### Ansible Playbooks

Ansible playbooks are used to automate the provisioning and management of the homelab infrastructure. These playbooks are stored in the `homelab-iac` repository and are executed from the `ai-master` control plane. Each playbook is designed to handle a specific task, such as installing software, configuring services, or setting up network interfaces.

### Role-Based Configuration

The homelab uses role-based configuration to ensure that each node is correctly configured for its assigned role. Roles are defined in the `homelab-iac` repository and are applied to nodes based on the information in the `inventory.json` and `profile_infra.yaml` files.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

The homelab uses a variety of ports for communication between nodes and services. The following table summarizes the ports used by each node:

| Node / Role Slot | Ports |
|:---|:---|
| Control Plane | 22 (SSH), 80 (HTTP), 443 (HTTPS) |
| Sensory & RAG Hub | 22 (SSH), 80 (HTTP), 443 (HTTPS), 5000 (STT/TTS), 6333 (Qdrant), 2049 (NFS) |
| Tier-1 Fast Tactician | 22 (SSH), 80 (HTTP), 443 (HTTPS), 8080 (LLaMA Server) |
| Tier-2 Deep Strategist | 22 (SSH), 80 (HTTP), 443 (HTTPS), 8080 (Deep Reasoning), 6333 (RAG Mirror), 5000 (Vision/ML Offload) |

### Systemd Services

The homelab uses Systemd services to manage the provisioning and management of the infrastructure. The following table summarizes the Systemd services used by each node:

| Node / Role Slot | Systemd Services |
|:---|:---|
| Control Plane | `raphael-web.service`, `ansible.service` |
| Sensory & RAG Hub | `raphael-router.service`, `stt-tts.service`, `qdrant.service`, `nfs.service` |
| Tier-1 Fast Tactician | `llama-server.service` |
| Tier-2 Deep Strategist | `deep-reasoning.service`, `rag-mirror.service`, `vision-ml-offload.service` |

### Playbooks

The homelab uses Ansible playbooks to automate the provisioning and management of the infrastructure. The following table summarizes the playbooks used by each node:

| Node / Role Slot | Playbooks |
|:---|:---|
| Control Plane | `control-plane.yml` |
| Sensory & RAG Hub | `sensory-rag-hub.yml` |
| Tier-1 Fast Tactician | `tier-1-fast-tactician.yml` |
| Tier-2 Deep Strategist | `tier-2-deep-strategist.yml` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible**: An open-source automation tool that automates application deployment, configuration management, and application orchestration.
- **Cluster 3-State Model**: A model that evaluates nodes for defined roles, detected roles, and future roles, with drift flagged as `DRIFT` or `SYNCED`.
- **Inventory File**: A file that maps hostnames to IP addresses and connection details.
- **Profile File**: A file that defines role slots, service assignments, and infrastructure profiles.
- **Role-Based Configuration**: A method of configuring infrastructure based on the assigned role of each node.
- **Systemd**: A system and service manager for Linux operating systems.
- **Playbook**: A script written in YAML that defines a series of tasks to be executed by Ansible.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:34 PM EST.*
