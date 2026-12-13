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
| Memory (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init System | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Networking

- **IP Address**: `${INVENTORY.worker-01.ip}`
- **SSH Port**: `${INVENTORY.worker-01.ssh_port}`
- **FQDN**: `${INVENTORY.worker-01.fqdn}`

### Roles

- **Defined**: `diskless-alpine-worker`
- **Future**: `seaweedfs-volume`

### Services

- **Defined**: None
- **Detected**: None
- **Future**: None

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **SSH**: 22
- **PXE Boot**: 67/68 (DHCP and TFTP)

### systemd

- **Service Units**: None defined

### Playbooks

- **Inventory**: `~/homelab-iac/inventory.json`
- **Profile**: `profile_infra.yaml`
- **Playbook**: `deploy_worker.yml`

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE**: Preboot Execution Environment — A standard for booting a computer over a network.
- **DHCP**: Dynamic Host Configuration Protocol — A network protocol used to assign IP addresses to devices on a network.
- **TFTP**: Trivial File Transfer Protocol — A simple protocol used for transferring files between a client and a server over a network.
- **FQDN**: Fully Qualified Domain Name — A unique name for a device on a network, including the domain name.
- **Drift**: The difference between the defined state (what the operator intends) and the detected state (what the machine is actually doing).
- **Diskless**: A system that does not use local storage, relying instead on remote storage or ephemeral storage.
- **Stateless**: A system that does not store state between operations, ensuring that each operation is independent of previous ones.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:25 PM EST.*
