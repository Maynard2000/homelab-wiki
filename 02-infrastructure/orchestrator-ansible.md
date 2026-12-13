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

The `inventory.json` file dynamically maps hostnames to IP addresses and connection details, ensuring that all nodes are correctly identified and configured. The `profile_infra.yaml` file defines the role slots, service assignments, and infrastructure profiles, providing a clear blueprint for the homelab's architecture.

### Playbooks & Roles

Ansible playbooks are organized into roles, each responsible for a specific function. For example, the `llama-server` role manages the bare-metal GPU inference service, while the `raphael-router` role configures the router node.

### Example Playbook

Here is an example of an Ansible playbook that deploys the `llama-server` role:

```yaml
---
- name: Deploy Llama Server
  hosts: maynard-Z170N-Gaming-5
  roles:
    - llama-server
```

## Deployment & Wiring

### Ports

The following ports are used in the homelab:

- **22** — SSH for remote access
- **80** — HTTP for web services
- **443** — HTTPS for secure web services
- **8080** — Additional web service port

### Systemd Services

The following systemd services are used in the homelab:

- **raphael-web** — The Raphael control plane service
- **ansible** — The Ansible controller service

### Playbooks

The following Ansible playbooks are used in the homelab:

- **deploy_infra.yml** — Deploys the infrastructure roles
- **update_services.yml** — Updates the services on all nodes

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible**: A configuration management and automation tool.
- **Cluster 3-State Model**: A model where each node is evaluated for defined, detected, and future roles.
- **DRIFT**: A state where the defined and detected states of a node diverge.
- **SYNCED**: A state where the defined and detected states of a node match.
- **Inventory**: A list of hosts and their associated details.
- **Profile**: A configuration file that defines the role slots, service assignments, and infrastructure profiles.
- **Role**: A self-contained set of tasks and variables that can be reused in multiple playbooks.
- **Playbook**: A list of tasks that are executed on one or more hosts.
- **Systemd**: A system and service manager for Linux operating systems.
- **SSH**: A network protocol for secure remote login and command execution.
- **HTTP**: A protocol for transmitting hypermedia documents over the World Wide Web.
- **HTTPS**: A protocol for transmitting hypermedia documents over the World Wide Web with security features.
- **Port**: A communication endpoint on a network device.
- **Bare-metal**: Refers to hardware that is not running an operating system.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:29 PM EST.*
