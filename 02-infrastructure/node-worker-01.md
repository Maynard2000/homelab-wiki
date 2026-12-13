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

`worker-01` is configured to boot over the network using PXE. It has the following network settings:

| Property | Value |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| Subnet Mask | `${INVENTORY.worker-01.subnet_mask}` |
| Gateway | `${INVENTORY.worker-01.gateway}` |
| DNS Servers | `${INVENTORY.worker-01.dns_servers}` |

### Storage

`worker-01` uses remote storage or ephemeral scratch space for any transient data. It does not have a local disk.

### Services

`worker-01` currently runs no defined services (`services.defined: []`, `services.detected: []`). It is a bare compute resource.

### Roles

| Role | Status |
|---|---|
| diskless-alpine-worker | Defined & Detected |
| seaweedfs-volume | Future |

## Deployment & Wiring

### Ports

`worker-01` does not expose any ports as it is a stateless compute node.

### Systemd

`worker-01` uses `systemd` for service management. No services are currently defined or detected.

### Playbooks

Playbooks are used to automate the deployment and configuration of `worker-01`. The following playbooks are relevant:

1. **PXE Boot Configuration** — Configures the PXE boot environment.
2. **Alpine Linux Installation** — Installs Alpine Linux on the node.
3. **Network Configuration** — Configures the network settings.
4. **Role Assignment** — Assigns the `diskless-alpine-worker` role to the node.
5. **Future Role Assignment** — Assigns the `seaweedfs-volume` role to the node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE (Preboot Execution Environment)**: A network boot protocol that allows a computer to boot from a network instead of a local disk.
- **Alpine Linux**: A lightweight Linux distribution designed for resource-constrained environments.
- **systemd**: A system and service manager for Linux operating systems.
- **Drift**: The difference between the defined state and the detected state of a system, indicating potential issues or misconfigurations.
- **Future Role**: A planned role for a node that is not yet defined but will be in the future.

These concepts are essential for understanding the architecture, configuration, and deployment of `worker-01` in the homelab cluster.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:26 AM EST.*
