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

The `inventory.json` file dynamically maps hostnames to IP addresses and connection details, ensuring that all nodes are correctly identified and configured. The `profile_infra.yaml` file defines the role slots, service assignments, and infrastructure profiles, providing a clear blueprint for the provisioning process.

### Playbooks & Roles

Ansible playbooks are organized into roles, each responsible for a specific aspect of the infrastructure. For example, the `llama-server` role is responsible for setting up the bare-metal GPU inference server, while the `raphael-router` role configures the router node.

### Example Playbook

Here is an example of an Ansible playbook that provisions a new node:

```yaml
---
- name: Provision a new node
  hosts: all
  become: yes
  roles:
    - role: base
    - role: {{ node_role }}
```

In this playbook, the `node_role` variable is dynamically set based on the role slot defined in the `profile_infra.yaml` file.

## Deployment & Wiring

### Ports

The following ports are used in the homelab:

- **22** — SSH for remote access
- **80** — HTTP for web services
- **443** — HTTPS for secure web services

### Systemd Services

The following systemd services are used in the homelab:

- **`ansible.service`** — Manages the Ansible controller
- **`raphael-web.service`** — Manages the Raphael control plane

### Playbooks

The following Ansible playbooks are used in the homelab:

- **`provision.yml`** — Provisions new nodes
- **`sync.yml`** — Synchronizes the infrastructure state

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible** — An open-source automation tool for configuration management, application deployment, and task automation.
- **Cluster 3-State Model** — A model where each node is evaluated for defined, detected, and future roles, with drift flagged as `DRIFT` or `SYNCED`.
- **Inventory File** — A file that maps hostnames to IP addresses and connection details.
- **Profile File** — A file that defines role slots, service assignments, and infrastructure profiles.
- **Role** — A self-contained set of tasks, variables, and files that can be reused across multiple playbooks.
- **Playbook** — A YAML file that defines a series of tasks to be executed on one or more hosts.
- **Systemd** — A system and service manager for Linux operating systems.
- **SSH** — A network protocol for secure remote login and command execution.
- **HTTP** — A protocol for transmitting data over the web.
- **HTTPS** — A protocol for transmitting data over the web using SSL/TLS encryption.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:48 PM EST.*
