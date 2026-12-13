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

Ansible playbooks are organized into roles, each responsible for a specific aspect of the infrastructure. For example, the `llama-server` role handles the deployment and configuration of the GPU inference server, while the `raphael-router` role manages the router service. Playbooks are executed on the control plane node `ai-master` and apply the defined roles to the appropriate nodes.

### Example Playbook

```yaml
---
- name: Deploy GPU Inference Server
  hosts: maynard-Z170N-Gaming-5
  roles:
    - llama-server
```

## Deployment & Wiring

### Ports & Services

The homelab's infrastructure uses a variety of ports and services to communicate between nodes. Key services include:

- **SSH** (22) — Secure shell for remote access.
- **HTTP/HTTPS** (80/443) — Web traffic.
- **NFS** (2049) — Network File System for shared storage.
- **Qdrant** (6333) — Vector similarity search engine.

### Systemd Services

Systemd services are used to manage the homelab's infrastructure components. Key services include:

- **raphael-web** — The control plane web interface.
- **raphael-router** — The router service.
- **llama-server** — The GPU inference server.

### Playbooks & Deployment

Playbooks are used to deploy and configure the homelab's infrastructure. Key playbooks include:

- **deploy_infra.yml** — Deploys the entire infrastructure.
- **update_roles.yml** — Updates the roles on all nodes.

### Example Deployment Command

```bash
ansible-playbook -i inventory.json deploy_infra.yml
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible** — A configuration management and automation tool.
- **Inventory** — A list of managed hosts and their attributes.
- **Profile** — A configuration file that defines the desired state of the infrastructure.
- **Role** — A self-contained set of tasks and handlers that can be reused across multiple playbooks.
- **Playbook** — A script that defines a series of tasks to be executed on one or more hosts.
- **Systemd** — A system and service manager for Linux operating systems.
- **NFS** — A distributed file system protocol.
- **Qdrant** — A vector similarity search engine.
- **DRIFT** — A state indicating that the defined and detected states of a node diverge.
- **SYNCED** — A state indicating that the defined and detected states of a node match.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:50 PM EST.*
