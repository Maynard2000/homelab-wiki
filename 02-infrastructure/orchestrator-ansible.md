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
    "ansible_user": "admin",
    "ansible_ssh_private_key_file": "/path/to/private_key"
  },
  "orin-nano": {
    "ansible_host": "192.168.1.101",
    "ansible_user": "admin",
    "ansible_ssh_private_key_file": "/path/to/private_key"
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
  vision_ml_offload: agx-orin
```

### Playbooks

Ansible playbooks are used to define the desired state of each node. Playbooks are located in the `homelab-iac` repository. Here is an example playbook snippet:

```yaml
---
- name: Configure control plane
  hosts: ai-master
  tasks:
    - name: Install Raphael control plane
      command: /path/to/install_script.sh
    - name: Start Raphael control plane
      command: /path/to/start_script.sh
```

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **22** — SSH for remote access
- **80** — HTTP for web services
- **443** — HTTPS for secure web services

### systemd

Systemd services are used to manage the lifecycle of services on each node. Here is an example systemd service snippet:

```ini
[Unit]
Description=Raphael Control Plane
After=network.target

[Service]
ExecStart=/path/to/start_script.sh
ExecStop=/path/to/stop_script.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### Playbooks

Ansible playbooks are used to deploy and configure services on each node. Playbooks are located in the `homelab-iac` repository. Here is an example playbook snippet:

```yaml
---
- name: Deploy and configure services
  hosts: all
  tasks:
    - name: Install dependencies
      apt:
        name: "{{ item }}"
        state: present
      loop:
        - python3
        - python3-pip
    - name: Install services
      pip:
        name: "{{ item }}"
        state: present
      loop:
        - raphael-web
        - raphael-router
        - llama-server
        - qdrant
        - nfs
        - deep-reasoning
        - vision-ml-offload
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible** — A configuration management and automation tool.
- **Cluster 3-State Model** — A model where each node is evaluated for defined, detected, and future roles.
- **DRIFT** — A state where the defined and detected states of a node diverge.
- **SYNCED** — A state where the defined and detected states of a node match.
- **Inventory** — A file that maps hostnames to IP addresses and connection details.
- **Profile** — A file that defines role slots, service assignments, and infrastructure profiles.
- **Playbook** — A file that defines the desired state of each node.
- **Systemd** — A system and service manager for Linux operating systems.
- **SSH** — A network protocol for secure remote login and command-line access.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:13 AM EST.*
