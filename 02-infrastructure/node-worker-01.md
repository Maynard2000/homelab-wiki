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

### Software & Services

The node is currently configured with the following software and services:

| Component | Description |
|---|---|
| Alpine Linux | Minimal Linux distribution designed for resource-constrained environments. |
| PXE Boot | Network-based boot process that allows the node to boot over the network. |
| RAM Disk | Entirely runs in RAM, providing fast access to resources. |
| Remote Storage | Relies on remote storage or ephemeral scratch space for data. |

### Role & Future Expansion

The node's current role is `diskless-alpine-worker`, indicating it is a bare compute resource. Its `future` role is `seaweedfs-volume`, suggesting plans to expand its functionality into distributed object storage.

## Deployment & Wiring

### Ports

The node does not expose any ports as it is designed to run entirely in RAM and rely on remote storage.

### Systemd

Systemd is used to manage services on the node. Since no services are defined, there are no systemd units to manage.

### Playbooks

Playbooks are used to automate the deployment and configuration of the node. The following playbooks are relevant:

| Playbook | Description |
|---|---|
| `deploy_worker.yml` | Deploys the worker node and configures its hardware and software. |
| `configure_worker.yml` | Configures the worker node's role and services. |
| `scale_worker.yml` | Scales the worker node's capacity and functionality. |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE (Preboot Execution Environment)**: A network-based boot process that allows a computer to boot from a network instead of a local hard drive.
- **RAM Disk**: A storage device that uses RAM (Random Access Memory) to store data, providing fast access to resources.
- **Diskless**: A system that does not use a local disk for storage, relying instead on network-based storage or ephemeral storage.
- **Stateless**: A system that does not store persistent state, allowing for easy reconfiguration and maintenance.
- **Ephemeral**: Data that is temporary and is not preserved between reboots or restarts.
- **Future Role**: A planned role or function that a system will have in the future, as opposed to its current role or function.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:48 AM EST.*
