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

Ansible playbooks are organized into roles, each responsible for a specific aspect of the infrastructure. For example, the `llama-server` role is responsible for setting up the bare-metal GPU inference server, while the `raphael-router` role configures the router node.

### Example Playbook

Here is an example of a simple Ansible playbook that sets up a basic web server:

```yaml
---
- name: Set up a basic web server
  hosts: webservers
  become: yes
  tasks:
    - name: Install Apache
      apt:
        name: apache2
        state: present

    - name: Ensure Apache is running
      service:
        name: apache2
        state: started
        enabled: yes
```

## Deployment & Wiring

### Ports

The following ports are used in the homelab:

- **80**: HTTP traffic
- **443**: HTTPS traffic
- **22**: SSH access

### Systemd Services

The following systemd services are used to manage the homelab's infrastructure:

- **raphael-web**: The control plane web interface
- **ansible-controller**: The Ansible controller service

### Playbooks

Ansible playbooks are used to deploy and manage the homelab's infrastructure. Playbooks are written in YAML and are organized into roles. Each role is responsible for a specific aspect of the infrastructure.

### Example Playbook Deployment

To deploy the `llama-server` role, you would run the following command:

```bash
ansible-playbook -i inventory.json roles/llama-server/main.yml
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible**: An open-source automation tool used to configure and manage infrastructure.
- **Cluster 3-State Model**: A model that evaluates nodes for defined, detected, and future roles, with drift flagged as `DRIFT` or `SYNCED`.
- **Inventory File**: A file that maps hostnames to IP addresses and connection details.
- **Profile File**: A file that defines role slots, service assignments, and infrastructure profiles.
- **Role**: A self-contained set of tasks and variables that can be reused in multiple playbooks.
- **Playbook**: A script written in YAML that defines a series of tasks to be executed on one or more hosts.
- **Systemd**: A system and service manager for Linux operating systems.
- **Port**: A communication endpoint on a network device.
- **SSH**: A network protocol that provides secure remote login and other network services over an insecure network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:15 PM EST.*
