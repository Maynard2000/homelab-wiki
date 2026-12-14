# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data migration concerns.

The node currently runs **no defined services** (`services.defined: []`, `services.detected: []`). It is a bare compute resource, ready to accept workloads as the cluster's needs evolve. Its `future` role of `seaweedfs-volume` indicates a planned expansion into distributed object storage, which would give the cluster a horizontally-scalable S3-compatible layer.

### Current Status

| Field | Value |
|---|---|
| Status (defined) | active |
| Status (detected) | unreachable |
| Drift | present |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | diskless-alpine-worker |

Defined and detected states are out of alignment — drift is present.

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments.

| Property | Source |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb} GB` |
| OS | `${INVENTORY.worker-01.os}` |
| Init System | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Network Configuration

`worker-01` is configured to boot over the network using PXE. It has the following network settings:

| Property | Value |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| Subnet Mask | `${INVENTORY.worker-01.subnet}` |
| Gateway | `${INVENTORY.worker-01.gateway}` |
| DNS Servers | `${INVENTORY.worker-01.dns}` |

### Role Configuration

The node is currently configured with the following roles:

| Role | Status |
|---|---|
| diskless-alpine-worker | Defined |
| seaweedfs-volume | Future |

### Service Configuration

The node is currently configured with no defined services. Future services include:

| Service | Port | Unit |
|---|---|---|
| seaweedfs-volume | 8080 | seaweedfs-volume.service |

## Deployment/Wiring

### Ports

| Port | Purpose |
|---|---|
| 6333 | Qdrant service |
| 8002 | Raphael-RAG service |
| 8080 | SeaweedFS Volume service |

### Systemd

The node uses systemd to manage services. The following services are managed by systemd:

| Service | Unit |
|---|---|
| qdrant | qdrant.service |
| raphael-rag | raphael-rag.service |
| llama-server | llama-server.service |

### Playbooks

The deployment of `worker-01` is managed using Ansible playbooks. The following playbooks are used:

| Playbook | Purpose |
|---|---|
| deploy-worker-01.yml | Deploys the worker-01 node |
| configure-worker-01.yml | Configures the worker-01 node |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE (Preboot Execution Environment)**: A network protocol that allows a computer to boot from a network instead of a local hard drive.
- **RAM (Random Access Memory)**: Temporary storage used by a computer to hold data and programs that are currently being used.
- **Drift**: The difference between the defined state of a system and its detected state, indicating that the system has changed in an unexpected way.
- **Diskless**: A system that does not have a local hard drive, relying instead on network storage or ephemeral storage.
- **Alpine Linux**: A lightweight Linux distribution designed for resource-constrained environments.
- **SeaweedFS**: An open-source, distributed file system designed to be simple, scalable, and highly available.
- **S3 (Simple Storage Service)**: A web service offered by Amazon Web Services (AWS) for storing and retrieving any amount of data at any time, from anywhere on the web.
- **Ansible**: An open-source automation tool that automates application deployment, configuration management, and application orchestration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:04 PM EST.*
