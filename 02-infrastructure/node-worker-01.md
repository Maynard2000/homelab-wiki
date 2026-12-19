# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine intended to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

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

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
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

### Role Definitions

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned at this time. The `services` block is empty across all three categories (`defined`, `detected`, `future`).

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and orchestration pipeline. Until registration is complete, the node will not appear in telemetry collection or topology maps built by `lab-runner/telemetry_payload.py`.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) reads `inventory.json`, merges node metadata, and collects live telemetry when `live=True`. Because `worker-01` is unreachable, any telemetry payload for this node will reflect its unreachable status. The `_merged_meta()` function defaults to a `WORKER` role badge with an empty `expected_services` list — consistent with the node's current bare state.

### Drift Resolution

Drift is present because the defined state says `active` but the detected state says `unreachable`. To resolve:

1. **Verify network boot** — confirm PXE/DHCP is serving the correct Alpine image to the node's MAC address.
2. **Check inventory values** — ensure `${INVENTORY.worker-01.ip}` and `${INVENTORY.worker-01.ssh_port}` in `inventory.json` are correct and reachable.
3. **Re-run discovery** — once the node is online, discovery should detect the `diskless-alpine-worker` role and clear drift.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server unit (systemd or Docker)
- Network-accessible storage endpoints
- Updated `services.defined` entries in `profile_infra.yaml` with port and unit mappings

No ports or systemd units are currently wired for this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a compatibility standard for self-hosted stores like SeaweedFS. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host. |
| **Drift** | A mismatch between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). Signals misconfiguration or downtime. |
| **Diskless** | A node with no local persistent storage; the OS and workloads run entirely in RAM or over the network. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with an S3-compatible API, used for object storage at scale. |
| **Telemetry** | Automated collection of runtime metrics and state from cluster nodes, used for monitoring and drift detection. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAM** | Random Access Memory — volatile memory; on diskless nodes, all OS and workload data resides here. |
| **Init** | The initialization system (e.g., systemd, OpenRC) that starts and manages services at boot. |
| **Docker** | A platform for running applications in lightweight, portable containers. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:14 AM EST.*
