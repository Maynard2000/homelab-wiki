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

The node is configured to boot over the network using PXE. The network settings are defined in the inventory file and injected into the node's configuration at runtime.

| Property | Source |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| Subnet Mask | `${INVENTORY.worker-01.subnet}` |
| Gateway | `${INVENTORY.worker-01.gateway}` |
| DNS Servers | `${INVENTORY.worker-01.dns}` |

### Roles & Services

The node is currently configured with the following roles and services:

#### Roles

| Role | Status |
|---|---|
| diskless-alpine-worker | Defined |
| seaweedfs-volume | Future |

#### Services

| Service | Port | Unit | State |
|---|---|---|---|
| *(none)* | *(none)* | *(none)* | *(none)* |

## Deployment & Wiring

### Ports

The node does not expose any ports directly. All communication is handled through the network and managed by the cluster's orchestration layer.

### Systemd

The node uses `systemd` for service management. The `systemd` configuration is managed through the `profile_infra.yaml` file and injected into the node at runtime.

### Playbooks

The node's configuration is managed using Ansible playbooks. The playbooks are located in the `~/homelab-iac/playbooks` directory and are executed using the `ansible-playbook` command.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE (Preboot Execution Environment)**: A network protocol that allows a computer to boot its operating system from a network server.
- **RAM (Random Access Memory)**: A type of computer memory that can be read and written to quickly.
- **Drift**: The difference between the defined state of a system and its actual state, which can indicate issues with configuration or maintenance.
- **Elastic Capacity**: The ability of a system to scale up or down based on demand, without requiring significant changes to its architecture.
- **Diskless**: A system that does not use local storage, relying instead on remote storage or ephemeral storage for data.
- **Alpine Linux**: A lightweight Linux distribution designed for resource-constrained environments.
- **Ansible**: An automation tool that simplifies the management of IT infrastructure.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:13 PM EST.*
