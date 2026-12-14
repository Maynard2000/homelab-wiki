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

### Playbooks & Roles

Ansible playbooks and roles are organized in the `homelab-iac` repository. Each role is designed to manage a specific aspect of the infrastructure. For example, the `llama-server` role manages the GPU inference service on the `maynard-Z170N-Gaming-5` node.

Here is an example of a simple role directory structure:

```
homelab-iac/
├── roles/
│   ├── llama-server/
│   │   ├── tasks/
│   │   │   └── main.yml
│   │   ├── handlers/
│   │   │   └── main.yml
│   │   ├── files/
│   │   ├── templates/
│   │   ├── vars/
│   │   │   └── main.yml
│   │   └── meta/
│   │       └── main.yml
│   └── ...
├── playbooks/
│   ├── deploy.yml
│   ├── update.yml
│   └── ...
├── inventory.json
└── profile_infra.yaml
```

## Deployment & Wiring

### Ports

The following ports are used in the homelab:

- **22** — SSH for remote access
- **80** — HTTP for web services
- **443** — HTTPS for secure web services
- **8080** — Additional web services

### Systemd

Systemd services are used to manage the homelab infrastructure. For example, the `raphael-web` service is managed by the following systemd unit file:

```ini
[Unit]
Description=Raphael Web Service
After=network.target

[Service]
User=admin
Group=admin
ExecStart=/usr/bin/python3 /opt/raphael-web/raphael-web.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

Ansible playbooks are used to deploy and manage the homelab infrastructure. Here is an example of a simple playbook to deploy the `llama-server` role:

```yaml
---
- name: Deploy Llama Server
  hosts: maynard-Z170N-Gaming-5
  roles:
    - llama-server
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible** — An open-source automation tool for configuration management, application deployment, and task automation.
- **Cluster 3-State Model** — A model where each node is evaluated for defined roles, detected roles, and future roles, with drift flagged as `DRIFT` or `SYNCED`.
- **Inventory File** — A file that maps hostnames to IP addresses and connection details.
- **Profile File** — A file that defines role slots, service assignments, and infrastructure profiles.
- **Role** — A self-contained set of tasks and handlers that can be reused across multiple playbooks.
- **Playbook** — A YAML file that defines a series of tasks to be executed on one or more hosts.
- **Systemd** — A system and service manager for Linux operating systems.
- **Port** — A communication endpoint on a network device.
- **SSH** — A network protocol for secure remote login and command-line access to network devices.
- **HTTP** — A protocol for transferring data over the World Wide Web.
- **HTTPS** — A protocol for transferring data over the World Wide Web with security features.
- **Web Service** — A service that provides data or functionality over the internet using HTTP or HTTPS.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:08 PM EST.*
