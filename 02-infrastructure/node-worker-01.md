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
| Memory | `${INVENTORY.worker-01.ram_gb}` GB |
| OS | `${INVENTORY.worker-01.os}` |
| Init System | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Network Configuration

The node is configured to boot over the network using PXE. It uses the following network settings:

| Property | Value |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| Subnet Mask | `${INVENTORY.worker-01.subnet_mask}` |
| Gateway | `${INVENTORY.worker-01.gateway}` |
| DNS Servers | `${INVENTORY.worker-01.dns_servers}` |

### Role Configuration

The node is currently configured with the following roles:

| Role | Description |
|---|---|
| diskless-alpine-worker | Minimal-footprint, stateless compute node |

### Future Role

The node is planned to have the following future role:

| Role | Description |
|---|---|
| seaweedfs-volume | Distributed object storage layer |

## Deployment/Wiring

### Ports

The node does not have any defined services, so there are no specific ports to configure.

### Systemd

The node uses `systemd` for service management. Since there are no defined services, there are no systemd units to manage.

### Playbooks

The deployment and configuration of the node are managed using Ansible playbooks. The relevant playbook is located at `~/homelab-iac/playbooks/worker-01.yml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE (Preboot Execution Environment)**: A network boot protocol that allows a computer to boot an operating system from a network server.
- **RAM (Random Access Memory)**: Temporary storage used by a computer to hold data and instructions that are currently being processed.
- **Drift**: The difference between the defined state of a system and its actual state, indicating that the system has changed from its intended configuration.
- **Elastic Capacity**: The ability of a system to scale up or down based on demand, without requiring significant changes to its architecture or configuration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:33 PM EST.*
