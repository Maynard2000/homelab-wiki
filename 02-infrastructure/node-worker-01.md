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

- **IP Address**: `${INVENTORY.worker-01.ip}`
- **Subnet**: `${INVENTORY.worker-01.subnet}`
- **Gateway**: `${INVENTORY.worker-01.gateway}`
- **DNS**: `${INVENTORY.worker-01.dns}`

### Storage

- **Remote Storage**: Ephemeral or remote storage for transient data.

### Services

- **Defined Services**: None (`services.defined: []`)
- **Detected Services**: None (`services.detected: []`)
- **Future Services**: None (`services.future: []`)

### Roles

- **Defined Role**: `diskless-alpine-worker`
- **Detected Role**: `diskless-alpine-worker`
- **Future Role**: `seaweedfs-volume`

## Deployment & Wiring

### Ports

- **PXE Boot**: Typically uses port 67 (DHCP) and 68 (TFTP)
- **SSH**: Port 22
- **HTTP/HTTPS**: Port 80/443 (if services are deployed)

### Systemd

- **Service Units**: None defined (`services.defined: []`)
- **Future Service Units**: None (`services.future: []`)

### Playbooks

- **Inventory Playbook**: `~/homelab-iac/inventory.yml`
- **Profile Playbook**: `~/homelab-iac/profile_infra.yaml`
- **Deployment Playbook**: `~/homelab-iac/deploy_worker.yml`

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE (Preboot Execution Environment)**: A network boot method that allows a computer to boot from a network server instead of a local hard drive.
- **DHCP (Dynamic Host Configuration Protocol)**: A network protocol used to automatically assign IP addresses and other network configuration parameters to devices on a network.
- **TFTP (Trivial File Transfer Protocol)**: A simple file transfer protocol used for booting computers over a network.
- **SSH (Secure Shell)**: A network protocol that provides secure, encrypted communication between two computers.
- **HTTP/HTTPS (Hypertext Transfer Protocol/HTTP Secure)**: Protocols used for transmitting data over the internet.
- **Alpine Linux**: A lightweight Linux distribution designed for resource-constrained environments.
- **Diskless**: A system that does not have a local hard drive, relying on networked storage for all data.
- **Stateless**: A system that does not store persistent data locally, ensuring that it can be easily replaced or re-imaged without data loss.
- **Drift**: The difference between the defined state (what the system is supposed to be) and the detected state (what the system is actually like).
- **Future Role**: A planned role or function that the system is expected to have in the future, but is not currently defined or detected.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:26 PM EST.*
