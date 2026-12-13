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

- **PXE Boot**: Configured to boot over the network using PXE.
- **IP Address**: Assigned dynamically via DHCP.
- **SSH Access**: Enabled with a predefined SSH key.

### Storage

- **Remote Storage**: Utilizes remote storage for persistent data.
- **Ephemeral Scratch Space**: Uses ephemeral storage for transient data.

### Services

- **Defined Services**: None.
- **Detected Services**: None.
- **Future Services**: Vision model (on-demand).

## Deployment/Wiring

### Ports

| Service | Port | Unit |
|---|---|---|
| Vision Model | ${INVENTORY.worker-01.services.vision.port} | ${INVENTORY.worker-01.services.vision.unit} |

### Systemd

- **Service Units**: None defined.
- **Future Units**: Vision model service.

### Playbooks

- **Inventory Playbook**: `~/homelab-iac/inventory.yml`
- **Profile Playbook**: `~/homelab-iac/profile_infra.yaml`
- **Deployment Playbook**: `~/homelab-iac/deploy_worker.yml`

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE**: Preboot Execution Environment — A standard for booting a computer over a network.
- **DHCP**: Dynamic Host Configuration Protocol — A network protocol used to automatically assign IP addresses to devices on a network.
- **SSH**: Secure Shell — A network protocol that provides secure encrypted communication between two networked computers.
- **RAM**: Random Access Memory — A type of computer memory that can be read and written to during the operation of a computer.
- **Ephemeral Storage**: Storage that is temporary and is lost when the system is powered off or rebooted.
- **Remote Storage**: Storage that is not physically located on the same machine as the system that is accessing it.
- **PXE Boot**: Booting a computer over a network using the PXE protocol.
- **Inventory**: A list of all the hardware and software assets in a network or system.
- **Profile**: A set of configuration settings that define the behavior of a system or application.
- **Playbook**: A script or set of instructions that automates a task or process.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:05 PM EST.*
