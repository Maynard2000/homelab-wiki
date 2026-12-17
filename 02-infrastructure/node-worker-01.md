# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data-migration concerns.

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

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly in the manifest.

| Spec | Source Template |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been formally onboarded into the cluster's discovery and management pipeline. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which carry `registered: true` and are actively tracked.

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | diskless-alpine-worker |
| Detected (observed) | *(none)* |
| Future (planned) | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically merge any `services.defined` entries into `expected_services` during topology builds, but since the list is empty, the node contributes no service endpoints to the cluster map.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM. There is no persistent root filesystem. Any stateful workload must write to remote storage (NFS, iSCSI, or a future SeaweedFS volume) or use tmpfs-backed scratch space.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) indicates one of:

- The node is powered off or disconnected from the network.
- PXE boot is failing and the node never reaches a running state.
- The discovery agent on the node is not yet configured or is unreachable.

To resolve drift, verify physical/network connectivity, confirm PXE provisioning is serving the correct Alpine image, and ensure the node can reach the discovery endpoint.

### Future: SeaweedFS Volume Integration

When the `seaweedfs-volume` role is activated, `worker-01` will run a SeaweedFS volume server. This would require:

- Defining a service entry in `profile_infra.yaml` under `services.defined` with the appropriate port and systemd unit.
- Ensuring the node has network-reachable persistent storage for volume data (or accepting the ephemeral nature of diskless operation).
- Updating the telemetry pipeline to detect and report the new service.

### Telemetry Integration

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json`, merges node metadata (including `role_badge` and `expected_services`), and produces a topology map. `worker-01` will appear in this map with its `WORKER` role badge and an empty service list until services are defined.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host on the network. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry-standard interface for storing and retrieving files via HTTP. SeaweedFS offers S3 compatibility. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files. It provides an S3-compatible API and is often used in homelabs for object storage. |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what is actually observed on the machine (`detected`). Drift signals that the node is not in its expected state. |
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot — ideal for diskless nodes that need scratch space without persistent storage. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable config files rather than manual processes. |
| **NFS** | Network File System — a protocol that allows a machine to access files over the network as if they were on a local disk. |
| **iSCSI** | Internet Small Computer Systems Interface — a protocol that delivers block-level storage over IP networks, making remote disks appear as local block devices. |
| **RAM** | Random Access Memory — volatile memory used for running processes; cleared on power-off. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access to a machine over a network. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., PXE, FQDN, IaC). |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:22 AM EST.*
