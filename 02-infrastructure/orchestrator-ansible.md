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

The `inventory.json` file dynamically maps hostnames to IP addresses and connection details. The `profile_infra.yaml` file defines role slots, service assignments, and infrastructure profiles.

### Playbooks & Roles

Playbooks are organized into roles, each responsible for a specific component or service. Key roles include:

- **`role/raphael-web`** — Manages the Raphael control plane web interface.
- **`role/raphael-router`** — Configures the router for network services.
- **`role/llama-server`** — Manages GPU inference services.
- **`role/qdrant`** — Deploys and manages the Qdrant vector database.

### Example Playbook

```yaml
---
- name: Provision homelab nodes
  hosts: all
  become: yes
  roles:
    - role/raphael-web
    - role/raphael-router
    - role/llama-server
    - role/qdrant
```

## Deployment & Wiring

### Ports

- **`ai-master`** (`192.168.1.100`):
  - **22** — SSH
  - **80** — HTTP
  - **443** — HTTPS

- **`orin-nano`** (`192.168.1.101`):
  - **22** — SSH
  - **5000** — STT/TTS
  - **6333** — Qdrant
  - **2049** — NFS

- **`maynard-Z170N-Gaming-5`** (`192.168.1.102`):
  - **22** — SSH
  - **8080** — GPU inference

- **`agx-orin`** (`192.168.1.103`):
  - **22** — SSH
  - **8081** — Deep reasoning
  - **8082** — Vision/ML offload

### Systemd Services

- **`ansible.service`** — Manages the Ansible controller service.
- **`raphael-web.service`** — Manages the Raphael control plane web service.

### Playbooks

- **`playbooks/provision.yml`** — Main playbook to provision all nodes.
- **`playbooks/update.yml`** — Playbook to update all nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible** — An open-source automation tool for configuration management, application deployment, and task automation.
- **Cluster 3-State Model** — A model where each node is evaluated for defined, detected, and future roles, with drift flagged as `DRIFT` or `SYNCED`.
- **Inventory File** — A file that maps hostnames to IP addresses and connection details.
- **Profile File** — A file that defines role slots, service assignments, and infrastructure profiles.
- **Role** — A self-contained set of tasks and handlers that can be reused across multiple playbooks.
- **Playbook** — A YAML file that defines a series of tasks to be executed on one or more hosts.
- **Systemd** — A system and service manager for Linux operating systems.
- **NFS** — Network File System, a distributed file system protocol.
- **Qdrant** — A vector database that allows efficient similarity search and clustering of high-dimensional vectors.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:46 AM EST.*
