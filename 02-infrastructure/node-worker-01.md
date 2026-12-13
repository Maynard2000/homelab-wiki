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

## Deployment/Wiring

### Ports

- **PXE Boot**: Typically uses port 67 (DHCP) and 68 (TFTP)
- **SSH**: Port 22 (default)

### Systemd

- **Service Units**: None defined
- **Future**: None defined

### Playbooks

- **Inventory**: `~/homelab-iac/inventory.json`
- **Profile**: `~/homelab-iac/profile_infra.yaml`

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE**: Preboot Execution Environment — A network boot protocol that allows a computer to boot from a network.
- **DHCP**: Dynamic Host Configuration Protocol — A network protocol used to assign IP addresses to devices on a network.
- **TFTP**: Trivial File Transfer Protocol — A simple file transfer protocol used for booting computers.
- **SSH**: Secure Shell — A network protocol providing secure encrypted communication between two networked computers.
- **RAM**: Random Access Memory — A type of computer memory that can be read and written to.
- **FQDN**: Fully Qualified Domain Name — A unique name for a computer on a network.
- **Drift**: The difference between the defined state (what is intended) and the detected state (what is observed).
- **Diskless**: A system that does not have a local hard disk or other persistent storage device.
- **Stateless**: A system that does not store state information between requests or sessions.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:44 PM EST.*
