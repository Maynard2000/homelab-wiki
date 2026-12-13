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
  tier1_fast_tactician: maynard-Z170N-Gaming-5
  tier2_deep_strategist: agx-orin

services:
  raphael_web: ai-master
  raphael_router: orin-nano
  llama_server: maynard-Z170N-Gaming-5
  qdrant: orin-nano
  nfs: orin-nano
```

### Playbooks & Roles

Playbooks are organized into roles, each responsible for a specific aspect of the infrastructure. For example, the `llama-server` role might look like this:

```yaml
---
- name: Deploy Llama Server
  hosts: tier1_fast_tactician
  roles:
    - role: llama-server
```

## Deployment & Wiring

### Ports

- **22** — SSH for remote access.
- **80** — HTTP for web services.
- **443** — HTTPS for secure web services.
- **8080** — Additional web service ports.

### Systemd Services

- **ansible.service** — Manages the Ansible controller.
- **raphael-web.service** — Manages the Raphael control plane.

### Playbook Execution

To execute a playbook, use the following command:

```bash
ansible-playbook -i inventory.json -e @profile_infra.yaml path/to/playbook.yml
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible** — A configuration management and automation tool.
- **Cluster 3-State Model** — A model where each node is evaluated for defined, detected, and future roles.
- **DRIFT** — A state where the defined and detected roles diverge.
- **SYNCED** — A state where the defined and detected roles match.
- **Inventory** — A file that maps hostnames to IP addresses and connection details.
- **Profile** — A file that defines role slots, service assignments, and infrastructure profiles.
- **Role** — A reusable set of tasks and variables that encapsulate a specific aspect of the infrastructure.
- **Playbook** — A script that defines a series of tasks to be executed on one or more hosts.
- **Systemd** — A system and service manager for Linux operating systems.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:52 AM EST.*
