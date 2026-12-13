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

`worker-01` is configured to boot over the network using PXE. The network settings are defined in the inventory file and injected into the node at boot time.

| Property | Value |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| Subnet Mask | `${INVENTORY.worker-01.subnet_mask}` |
| Gateway | `${INVENTORY.worker-01.gateway}` |
| DNS Servers | `${INVENTORY.worker-01.dns_servers}` |

### Role Configuration

The node's role is defined as `diskless-alpine-worker`, indicating that it is a minimal compute node without persistent storage. The future role is `seaweedfs-volume`, indicating that the node will be used for distributed object storage.

| Role | Status |
|---|---|
| Defined Role | diskless-alpine-worker |
| Detected Role | diskless-alpine-worker |
| Future Role | seaweedfs-volume |

### Service Configuration

The node currently has no defined or detected services. It is a bare compute resource, ready to accept workloads as the cluster's needs evolve.

| Service | Status |
|---|---|
| Defined Services | [] |
| Detected Services | [] |
| Future Services | [] |

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

The node does not have any defined ports. It is a bare compute resource, ready to accept workloads as the cluster's needs evolve.

| Port | Service |
|---|---|
| None | None |

### systemd

The node does not have any defined systemd services. It is a bare compute resource, ready to accept workloads as the cluster's needs evolve.

| Service | Unit | State |
|---|---|---|
| None | None | None |

### Playbooks

The node does not have any defined playbooks. It is a bare compute resource, ready to accept workloads as the cluster's needs evolve.

| Playbook | Description |
|---|---|
| None | None |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE (Preboot Execution Environment)**: A network boot protocol that allows a computer to boot an operating system from a network server.
- **Alpine Linux**: A lightweight Linux distribution designed for resource-constrained environments.
- **Diskless**: A system that does not have a local hard drive, relying instead on network storage or ephemeral storage.
- **Stateless**: A system that does not store data locally, making it easy to scale and maintain.
- **Drift**: The difference between the defined state of a system and its actual state, indicating that the system has changed in an unintended way.
- **Inventory**: A list of all the hardware and software assets in a system, used to manage and provision resources.
- **Profile**: A set of configuration files that define the desired state of a system.
- **IAC (Infrastructure as Code)**: A method of managing infrastructure using code, allowing for automation, version control, and collaboration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:42 AM EST.*
