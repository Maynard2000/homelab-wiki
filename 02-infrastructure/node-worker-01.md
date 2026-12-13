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

The node is configured to boot over the network using PXE. It has a static IP address and a hostname.

| Property | Value |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| Hostname | `worker-01` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Configuration

The node has a defined role of `diskless-alpine-worker` and a future role of `seaweedfs-volume`.

| Role | Status |
|---|---|
| Defined | diskless-alpine-worker |
| Future | seaweedfs-volume |

### Service Configuration

The node currently has no defined or detected services. It is a bare compute resource.

| Service | Status |
|---|---|
| Defined | [] |
| Detected | [] |
| Future | [] |

## Deployment & Wiring

### Ports

The node does not have any defined ports. It is a bare compute resource.

### Systemd

The node uses `systemd` for service management. It has no defined services, so there are no systemd units to manage.

### Playbooks

The node is managed using Ansible playbooks. The `profile_infra.yaml` file is used to define the node's configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE (Preboot Execution Environment)**: A network boot protocol that allows a computer to boot its operating system from a network server.
- **RAM (Random Access Memory)**: A type of computer memory that can be read and written to during the operation of a computer.
- **FQDN (Fully Qualified Domain Name)**: A unique name for a computer on a network, consisting of a hostname and a domain name.
- **Drift**: The difference between the defined state of a system and its actual state, which can indicate issues with configuration or maintenance.
- **Alpine Linux**: A lightweight Linux distribution that is designed for resource-constrained systems.
- **Docker**: A platform that uses OS-level virtualization to package and run applications in software containers.
- **systemd**: A system and service manager for Linux operating systems.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:11 PM EST.*
