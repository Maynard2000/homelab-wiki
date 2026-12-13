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

### Networking

The node is configured to boot over the network using PXE. It has a fixed IP address and a hostname.

| Property | Value |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| Hostname | `worker-01` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles & Services

The node has a defined role of `diskless-alpine-worker` and a future role of `seaweedfs-volume`. It currently has no defined or detected services.

| Role | Status |
|---|---|
| diskless-alpine-worker | Defined |
| seaweedfs-volume | Future |

## Deployment & Wiring

### Ports

The node has no defined services, so it does not require any specific ports.

### Systemd

The node uses `systemd` for service management. There are no defined services, so there are no systemd units to manage.

### Playbooks

The node is managed using Ansible playbooks. The `profile_infra.yaml` file is used to define the node's configuration, and the `worker-01` playbook is used to deploy the node.

| Playbook | Description |
|---|---|
| profile_infra.yaml | Defines the node's configuration |
| worker-01 | Deploys the node |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE (Preboot Execution Environment)**: A network protocol that allows a computer to boot an operating system from a network server.
- **RAM (Random Access Memory)**: Temporary storage used by a computer to hold data and instructions that are currently being used.
- **Drift**: The difference between the defined state of a system and its actual state, which can indicate issues or misconfigurations.
- **Unreachable**: Indicates that the system is not responding to network requests, which can be due to network issues or the system being down.
- **Future**: Refers to planned work or changes that are not yet implemented, which can help in anticipating and preparing for future needs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:21 AM EST.*
