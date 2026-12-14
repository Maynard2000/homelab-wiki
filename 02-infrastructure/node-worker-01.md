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
| Role (detected) | *(none)* |

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime.

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments.

| Property | Source |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been fully onboarded into the cluster's active management plane — it exists in the inventory definition but is not yet under automated provisioning or monitoring.

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not current intent.

### Services

No services are defined, detected, or planned for this node at present. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will collect any services that appear at runtime and merge them into the expected-services list, but currently the node is a blank slate.

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs. The root filesystem is mounted as a RAM disk (tmpfs), meaning all state is ephemeral. Any persistent data must be provided via:

- **Network-attached storage** (NFS, iSCSI, or SeaweedFS once the `seaweedfs-volume` role is activated)
- **Ephemeral scratch space** in RAM, lost on reboot

### Ports & Connectivity

No service ports are currently defined. When the `seaweedfs-volume` role is activated, the node will need:

- **SeaweedFS volume server port** (typically 8080 for the volume server)
- **SSH access** on `${INVENTORY.worker-01.ssh_port}` for management

### Systemd & Init

The init system is templated (`${INVENTORY.worker-01.init}`). For a diskless Alpine node, this is typically **OpenRC** or a minimal **systemd** profile. Any services brought online would require corresponding unit files injected at boot via the provisioning pipeline.

### Playbooks & Automation

Since `registered: false`, no Ansible playbooks or automated bringup procedures are currently wired for this node. To activate it:

1. Set `registered: true` in `profile_infra.yaml`
2. Populate `inventory.json` with concrete IP, SSH port, and FQDN values
3. Define services under `services.defined` with unit names and ports
4. Run the discovery pipeline to confirm `detected` state aligns with `defined`

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) indicates the node is either powered off, network-disconnected, or not yet PXE-booted. Bringing it online and confirming SSH reachability will allow the discovery pipeline to update the `detected` state and clear drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol for booting a computer over the network without a local OS or disk. |
| **tmpfs** | A temporary filesystem that resides in RAM. Data is lost on reboot. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object stores. |
| **SeaweedFS** | An open-source distributed object storage system designed for high performance and horizontal scalability. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.homelab.local`). |
| **Drift** | A mismatch between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAM disk** | A block of RAM treated as a disk drive; used here as the root filesystem for diskless operation. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **iSCSI** | Internet Small Computer Systems Interface — a protocol for transporting SCSI commands over IP networks, enabling block-level remote storage. |

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:00 PM EST.*
