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

The `inventory.json` file dynamically maps hostnames to IP addresses and connection details. Here’s an example snippet:

```json
{
  "ai-master": {
    "ansible_host": "192.168.1.100",
    "ansible_user": "admin",
    "ansible_ssh_private_key_file": "/path/to/private/key"
  },
  "orin-nano": {
    "ansible_host": "192.168.1.101",
    "ansible_user": "admin",
    "ansible_ssh_private_key_file": "/path/to/private/key"
  }
}
```

The `profile_infra.yaml` file defines role slots, service assignments, and infrastructure profiles. Here’s an example snippet:

```yaml
role_slots:
  control_plane: ai-master
  sensory_rag_hub: orin-nano
  tier_1_fast_tactician: maynard-Z170N-Gaming-5
  tier_2_deep_strategist: agx-orin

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

Ansible playbooks are used to automate the provisioning and management of the homelab. Playbooks are written in YAML and are stored in the `homelab-iac` repository. Here’s an example of a simple playbook:

```yaml
---
- name: Provision Control Plane
  hosts: ai-master
  tasks:
    - name: Install Raphael control plane
      command: /path/to/install/raphael-web.sh
```

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

The following ports are used in the homelab:

- **22** — SSH for remote access
- **80** — HTTP for web services
- **443** — HTTPS for secure web services

### Systemd

Systemd services are used to manage the homelab infrastructure. Here’s an example of a simple systemd service file:

```ini
[Unit]
Description=Raphael Control Plane
After=network.target

[Service]
ExecStart=/path/to/raphael-web.sh
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

Playbooks are used to deploy and manage the homelab infrastructure. Playbooks are written in YAML and are stored in the `homelab-iac` repository. Here’s an example of a simple playbook:

```yaml
---
- name: Provision Control Plane
  hosts: ai-master
  tasks:
    - name: Install Raphael control plane
      command: /path/to/install/raphael-web.sh
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible** — An open-source automation tool that automates application deployment, configuration management, and application orchestration.
- **Cluster 3-State Model** — A model that evaluates nodes for defined roles, detected roles, and future roles, with drift flagged as `DRIFT` or `SYNCED`.
- **Inventory** — A file that maps hostnames to IP addresses and connection details.
- **Profile** — A file that defines role slots, service assignments, and infrastructure profiles.
- **Playbook** — A file written in YAML that automates the provisioning and management of infrastructure.
- **Systemd** — A system and service manager for Linux operating systems.
- **SSH** — A network protocol that provides secure encrypted communication between two networked computers.
- **HTTP** — A protocol for transmitting data over the World Wide Web.
- **HTTPS** — A protocol for transmitting data over the World Wide Web with security features.
- **TCP/IP** — A set of communication protocols used for interconnecting network devices.
- **IP** — A protocol used to identify and locate devices on a network.
- **MAC** — A hardware address used to identify a network interface controller.
- **DNS** — A system that translates domain names into IP addresses.
- **NFS** — A protocol that allows a client to mount a file system over a network and access it as if it were a local file system.
- **STT** — Speech-to-Text, a technology that converts spoken language into text.
- **TTS** — Text-to-Speech, a technology that converts text into spoken language.
- **Qdrant** — A vector database that allows for efficient similarity search and retrieval of data.
- **Bare-metal GPU Inference** — The process of running machine learning models on bare-metal GPUs for inference.
- **Deep Reasoning** — The process of using machine learning algorithms to perform complex reasoning tasks.
- **Vision/ML Offload** — The process of offloading machine learning tasks to specialized hardware, such as GPUs or TPUs, for improved performance.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:12 PM EST.*
