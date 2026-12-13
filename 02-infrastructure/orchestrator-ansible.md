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

The `inventory.json` file dynamically maps hostnames to IP addresses and connection details. It is structured as follows:

```json
{
  "ai-master": {
    "ansible_host": "192.168.1.100",
    "ansible_user": "admin",
    "ansible_ssh_private_key_file": "/path/to/private_key"
  },
  "orin-nano": {
    "ansible_host": "192.168.1.101",
    "ansible_user": "admin",
    "ansible_ssh_private_key_file": "/path/to/private_key"
  },
  "maynard-Z170N-Gaming-5": {
    "ansible_host": "192.168.1.102",
    "ansible_user": "admin",
    "ansible_ssh_private_key_file": "/path/to/private_key"
  },
  "agx-orin": {
    "ansible_host": "192.168.1.103",
    "ansible_user": "admin",
    "ansible_ssh_private_key_file": "/path/to/private_key"
  }
}
```

The `profile_infra.yaml` file defines role slots, service assignments, and infrastructure profiles. It is structured as follows:

```yaml
role_slots:
  control_plane:
    - ai-master
  sensory_rag_hub:
    - orin-nano
  tier_1_fast_tactician:
    - maynard-Z170N-Gaming-5
  tier_2_deep_strategist:
    - agx-orin

services:
  raphael_web:
    role_slots: [control_plane]
  raphael_router:
    role_slots: [sensory_rag_hub]
  llama_server:
    role_slots: [tier_1_fast_tactician]
  qdrant:
    role_slots: [sensory_rag_hub]
  nfs:
    role_slots: [sensory_rag_hub]
  deep_reasoning:
    role_slots: [tier_2_deep_strategist]
  vision_ml_offload:
    role_slots: [tier_2_deep_strategist]
```

### Playbooks

Playbooks are written in YAML and are located in the `~/homelab-iac/playbooks` directory. Each playbook is designed to manage a specific role or service. For example, the `deploy_raphael_web.yml` playbook is responsible for deploying the Raphael control plane on the `ai-master` node.

```yaml
---
- name: Deploy Raphael Web
  hosts: ai-master
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name: "{{ item }}"
        state: present
      loop:
        - nginx
        - python3
        - python3-pip

    - name: Copy Raphael Web files
      copy:
        src: /path/to/raphael-web
        dest: /var/www/html

    - name: Start and enable Nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

Each node has specific ports that need to be open for communication. For example, the `ai-master` node needs to have ports 80 and 443 open for Nginx, and the `orin-nano` node needs to have ports 22 and 8080 open for SSH and Qdrant, respectively.

### Systemd

Systemd services are used to manage the lifecycle of services on each node. For example, the `raphael-web` service is managed by the following Systemd unit file:

```ini
[Unit]
Description=Raphael Web Service
After=network.target

[Service]
User=admin
Group=admin
ExecStart=/usr/bin/python3 /var/www/html/raphael-web.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

Playbooks are used to automate the deployment and configuration of services on each node. For example, the `deploy_raphael_web.yml` playbook is used to deploy the Raphael control plane on the `ai-master` node.

```yaml
---
- name: Deploy Raphael Web
  hosts: ai-master
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name: "{{ item }}"
        state: present
      loop:
        - nginx
        - python3
        - python3-pip

    - name: Copy Raphael Web files
      copy:
        src: /path/to/raphael-web
        dest: /var/www/html

    - name: Start and enable Nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible**: An open-source automation tool that automates application deployment, configuration management, and application orchestration.
- **Cluster 3-State Model**: A model that evaluates nodes for defined roles, detected roles, and future roles, with drift flagged as `DRIFT` or `SYNCED`.
- **Inventory File**: A file that maps hostnames to IP addresses and connection details.
- **Profile File**: A file that defines role slots, service assignments, and infrastructure profiles.
- **Playbook**: A file written in YAML that automates the deployment and configuration of services on each node.
- **Systemd**: A system and service manager for Linux operating systems.
- **Port**: A communication endpoint on a network device.
- **Role Slot**: A slot in the infrastructure that can be assigned a specific role or service.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:08 PM EST.*
