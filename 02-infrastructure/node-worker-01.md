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
| Status (detected) | active |
| Drift | none |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | diskless-alpine-worker |

Defined and detected states are in full alignment — no drift.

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

`worker-01` is configured to boot over the network using PXE. The network settings are managed via DHCP and the hostname is set to `worker-01`.

### Storage

Since `worker-01` is diskless, it relies on remote storage or ephemeral scratch space for any transient data. This is managed through the homelab's storage management system.

## Deployment & Wiring

### Ports

| Service | Port | Unit |
|---|---|---|
| Qdrant | 6333 | qdrant.service |
| Raphael-RAG | 8002 | raphael-rag.service |
| Llama-Server | 8080 | llama-server.service |

### Systemd

Systemd services are managed through the `profile_infra.yaml` file. Each service is defined with its port, unit file, and state.

### Playbooks

Playbooks are used to automate the deployment and configuration of `worker-01`. The primary playbook is `deploy_worker.yml`, which handles the installation of Alpine Linux, configuration of network settings, and the installation of necessary services.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE (Preboot Execution Environment)**: A network protocol that allows a computer to boot from a network instead of a local hard drive.
- **RAM (Random Access Memory)**: Temporary storage used by a computer to hold data and programs that are currently being used.
- **Diskless**: A system that does not have a permanent storage device, such as a hard drive, and relies on network storage or other means for data persistence.
- **Alpine Linux**: A lightweight Linux distribution designed for resource-constrained environments.
- **Systemd**: A system and service manager for Linux operating systems.
- **Playbook**: A script used in configuration management to automate the deployment and configuration of systems.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:09 AM EST.*
