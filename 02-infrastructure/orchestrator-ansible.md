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

The `inventory.json` file dynamically maps hostnames to IP addresses and connection details. The `profile_infra.yaml` file defines role slots, service assignments, and infrastructure profiles. These files ensure that all nodes are correctly configured and provisioned based on their roles.

### Playbooks & Roles

Ansible playbooks are organized into roles, each responsible for a specific aspect of the infrastructure. For example, the `llama-server` role manages the bare-metal GPU inference service, while the `raphael-router` role configures the router. Playbooks are executed on the control plane node `ai-master` and apply changes to the target nodes.

### Systemd & Automation

Systemd services are used to manage the lifecycle of Ansible and other critical components. For example, the `ansible-playbook` service is responsible for executing playbooks, while the `inventory-sync` service ensures that the inventory file is up-to-date.

## Deployment & Wiring

### Ports

- **22** — SSH for remote access.
- **80** — HTTP for web access.
- **443** — HTTPS for secure web access.

### Systemd Services

- **ansible-playbook** — Executes Ansible playbooks.
- **inventory-sync** — Synchronizes the inventory file.

### Playbooks

Playbooks are written in YAML and are located in the `~/homelab-iac/playbooks` directory. Each playbook is associated with a specific role and is executed on the control plane node `ai-master`. Playbooks are executed using the `ansible-playbook` command.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible** — An open-source automation tool used to configure and manage infrastructure.
- **Cluster 3-State Model** — A model that evaluates nodes for defined, detected, and future roles.
- **Inventory File** — A file that maps hostnames to IP addresses and connection details.
- **Profile File** — A file that defines role slots, service assignments, and infrastructure profiles.
- **Role** — A self-contained set of tasks and variables that can be reused across multiple playbooks.
- **Systemd** — A system and service manager for Linux operating systems.
- **Playbook** — A set of instructions written in YAML that are executed by Ansible to configure and manage infrastructure.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:27 AM EST.*
