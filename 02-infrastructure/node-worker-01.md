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
| OS | ${INVENTORY.worker-01.os} |
| Init System | ${INVENTORY.worker-01.init} |
| Docker | ${INVENTORY.worker-01.docker} |

### Networking

- **IP Address**: `${INVENTORY.worker-01.ip}`
- **Subnet**: `${INVENTORY.worker-01.subnet}`
- **Gateway**: `${INVENTORY.worker-01.gateway}`
- **DNS**: `${INVENTORY.worker-01.dns}`

### Storage

- **Remote Storage**: Utilizes NFS or iSCSI for persistent data.
- **Ephemeral Storage**: `/dev/shm` for transient data.

### Services

- **Defined Services**: None
- **Detected Services**: None
- **Future Services**: `vision-model` (on-demand)

## Deployment & Wiring

### Ports

| Service | Port | Unit |
|---|---|---|
| vision-model | ${INVENTORY.worker-01.services.vision.port} | ${INVENTORY.worker-01.services.vision.unit} |

### Systemd

- **Unit Files**: Managed via Ansible playbooks.
- **Service Management**: `systemctl start/stop/restart <service-unit>`

### Ansible Playbooks

- **Inventory**: `~/homelab-iac/inventory.json`
- **Playbook**: `~/homelab-iac/playbooks/deploy-worker.yml`

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE**: Preboot Execution Environment — A network protocol that allows a computer to boot from a network.
- **NFS**: Network File System — A distributed file system protocol that allows a user on a client computer to access files over a network as if they were on the local file system.
- **iSCSI**: Internet Small Computer System Interface — A network-attached storage protocol that provides block-level access to storage devices over a network.
- **RAM**: Random Access Memory — A type of volatile memory that stores data temporarily while a computer is running.
- **Drift**: The difference between the defined state (what the system should be) and the detected state (what the system actually is).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:46 PM EST.*
