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

The `inventory.json` file dynamically maps hostnames to IP addresses and connection details, ensuring that all nodes are correctly identified and configured. The `profile_infra.yaml` file defines the role slots, service assignments, and infrastructure profiles, providing a clear blueprint for the system's architecture.

### Playbooks & Roles

Ansible playbooks are organized into roles, each responsible for a specific aspect of the system. For example, the `llama-server` role is responsible for setting up the bare-metal GPU inference server, while the `raphael-router` role configures the router.

### Example Playbook

Here is an example of a simple Ansible playbook that sets up a basic web server:

```yaml
---
- name: Set up a basic web server
  hosts: webservers
  roles:
    - webserver
```

### Example Role

Here is an example of an Ansible role that sets up a basic web server:

```yaml
---
- name: Install Apache
  apt:
    name: apache2
    state: present

- name: Start Apache
  service:
    name: apache2
    state: started
    enabled: yes
```

## Deployment & Wiring

### Ports

The following ports are used in the homelab:

| Port | Description |
|:---|:---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 8080 | Custom application |

### Systemd Services

The following systemd services are used in the homelab:

| Service | Description |
|:---|:---|
| raphael-web | The Raphael control plane web interface |
| raphael-router | The router service |
| llama-server | The bare-metal GPU inference server |

### Playbooks

The following Ansible playbooks are used in the homelab:

| Playbook | Description |
|:---|:---|
| setup-infra | Sets up the infrastructure |
| deploy-webserver | Deploys a web server |
| deploy-gpu-server | Deploys a GPU server |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible**: A configuration management and automation tool.
- **Cluster 3-State Model**: A model where each node is evaluated for defined, detected, and future roles.
- **DRIFT**: A state where the defined and detected states of a node diverge.
- **SYNCED**: A state where the defined and detected states of a node match.
- **Inventory**: A list of managed hosts and their attributes.
- **Profile**: A configuration file that defines the role slots, service assignments, and infrastructure profiles.
- **Role**: A self-contained set of tasks that can be reused in multiple playbooks.
- **Playbook**: A set of instructions that tell Ansible what to do.
- **Systemd**: A system and service manager for Linux operating systems.
- **SSH**: A network protocol that provides secure remote login and other network services over an insecure network.
- **HTTP**: A protocol for transferring data on the World Wide Web.
- **HTTPS**: A protocol for transferring data on the World Wide Web securely.
- **Custom Application**: A software application that is not part of the standard set of applications provided by the operating system.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:37 PM EST.*
