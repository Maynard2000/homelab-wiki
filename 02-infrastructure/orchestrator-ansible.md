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
  control_plane:
    - ai-master
  sensory_rag_hub:
    - orin-nano
  tier_1_fast_tactician:
    - maynard-Z170N-Gaming-5
  tier_2_deep_strategist:
    - agx-orin

service_assignments:
  raphael_web:
    - ai-master
  raphael_router:
    - orin-nano
  llama_server:
    - maynard-Z170N-Gaming-5
  qdrant:
    - orin-nano
  nfs:
    - orin-nano
  deep_reasoning:
    - agx-orin
  rag_mirror:
    - agx-orin
  vision_ml_offload:
    - agx-orin
```

### Playbooks & Roles

Ansible playbooks are organized into roles, each responsible for a specific task. For example, the `llama-server` role might look like this:

```yaml
# roles/llama-server/tasks/main.yml
- name: Install dependencies
  apt:
    name: "{{ item }}"
    state: present
  loop:
    - python3
    - python3-pip

- name: Install llama-server
  pip:
    name: llama-server
    state: present
```

## Deployment & Wiring

### Ports

- **22** — SSH for remote access.
- **80** — HTTP for web services.
- **443** — HTTPS for secure web services.

### Systemd Services

- **`ansible.service`** — Manages the Ansible controller.
- **`raphael-web.service`** — Manages the Raphael control plane.

### Playbooks

Playbooks are executed using the `ansible-playbook` command. For example, to apply the `llama-server` role to `maynard-Z170N-Gaming-5`, you would run:

```sh
ansible-playbook -i inventory.json -l maynard-Z170N-Gaming-5 roles/llama-server/main.yml
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible** — An open-source automation tool for configuration management, application deployment, and task automation.
- **Cluster 3-State Model** — A model where each node is evaluated for defined, detected, and future roles, with drift flagged as `DRIFT` or `SYNCED`.
- **Inventory File** — A file that maps hostnames to IP addresses and connection details.
- **Profile File** — A file that defines role slots, service assignments, and infrastructure profiles.
- **Role** — A self-contained set of tasks and handlers that can be reused across multiple playbooks.
- **Playbook** — A YAML file that defines a series of tasks to be executed on one or more hosts.
- **Systemd** — A system and service manager for Linux operating systems.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:07 AM EST.*
