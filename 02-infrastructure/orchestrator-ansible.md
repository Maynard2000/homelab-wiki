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

The `inventory.json` file dynamically maps hostnames to IP addresses and connection details. Here is an example snippet:

```json
{
  "ai-master": {
    "ansible_host": "192.168.1.100",
    "ansible_user": "admin"
  },
  "orin-nano": {
    "ansible_host": "192.168.1.101",
    "ansible_user": "admin"
  },
  "maynard-Z170N-Gaming-5": {
    "ansible_host": "192.168.1.102",
    "ansible_user": "admin"
  },
  "agx-orin": {
    "ansible_host": "192.168.1.103",
    "ansible_user": "admin"
  }
}
```

The `profile_infra.yaml` file defines role slots, service assignments, and infrastructure profiles. Here is an example snippet:

```yaml
role_slots:
  control_plane: ai-master
  sensory_rag_hub: orin-nano
  tier1_fast_tactician: maynard-Z170N-Gaming-5
  tier2_deep_strategist: agx-orin

services:
  raphael_web: ai-master
  raphael_router: orin-nano
  llama_server: maynard-Z170N-Gaming-5
  qdrant: orin-nano
  nfs: orin-nano
  deep_reasoning: agx-orin
  rag_mirror: agx-orin
  vision_ml_offload: agx-orin
```

### Playbooks

Ansible playbooks are used to automate the provisioning and management of the homelab nodes. Here is an example playbook snippet:

```yaml
---
- name: Provision homelab nodes
  hosts: all
  become: yes
  tasks:
    - name: Ensure raphael-web is installed
      apt:
        name: raphael-web
        state: present

    - name: Ensure raphael-router is installed
      apt:
        name: raphael-router
        state: present

    - name: Ensure llama-server is installed
      apt:
        name: llama-server
        state: present

    - name: Ensure qdrant is installed
      apt:
        name: qdrant
        state: present

    - name: Ensure nfs is installed
      apt:
        name: nfs-kernel-server
        state: present

    - name: Ensure deep_reasoning is installed
      apt:
        name: deep-reasoning
        state: present

    - name: Ensure rag_mirror is installed
      apt:
        name: rag-mirror
        state: present

    - name: Ensure vision_ml_offload is installed
      apt:
        name: vision-ml-offload
        state: present
```

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **22**: SSH for remote management.
- **80**: HTTP for web services.
- **443**: HTTPS for secure web services.
- **8080**: Additional web services.

### systemd

Systemd services are used to manage the homelab nodes. Here is an example systemd service snippet:

```ini
[Unit]
Description=Raphael Web Service
After=network.target

[Service]
User=admin
ExecStart=/usr/bin/raphael-web
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

Ansible playbooks are used to deploy and manage the homelab nodes. Here is an example playbook snippet:

```yaml
---
- name: Deploy homelab nodes
  hosts: all
  become: yes
  tasks:
    - name: Ensure raphael-web is installed
      apt:
        name: raphael-web
        state: present

    - name: Ensure raphael-router is installed
      apt:
        name: raphael-router
        state: present

    - name: Ensure llama-server is installed
      apt:
        name: llama-server
        state: present

    - name: Ensure qdrant is installed
      apt:
        name: qdrant
        state: present

    - name: Ensure nfs is installed
      apt:
        name: nfs-kernel-server
        state: present

    - name: Ensure deep_reasoning is installed
      apt:
        name: deep-reasoning
        state: present

    - name: Ensure rag_mirror is installed
      apt:
        name: rag-mirror
        state: present

    - name: Ensure vision_ml_offload is installed
      apt:
        name: vision-ml-offload
        state: present
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible**: An open-source automation tool for configuration management, application deployment, and task automation.
- **Cluster 3-State Model**: A model where each node is evaluated for defined roles, detected roles, and future roles, with drift flagged as `DRIFT` or `SYNCED`.
- **Inventory**: A file that maps hostnames to IP addresses and connection details.
- **Profile**: A file that defines role slots, service assignments, and infrastructure profiles.
- **Playbook**: A YAML file that contains a series of tasks to be executed by Ansible.
- **Systemd**: A system and service manager for Linux operating systems.
- **SSH**: A network protocol for secure remote login and command-line access to computer systems.
- **TLS/SSL**: A protocol for establishing secure connections over the internet.
- **NFS**: A distributed file system protocol that allows a client to access files over a network as if they were local files.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:31 PM EST.*
