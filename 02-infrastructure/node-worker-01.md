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
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

The node is **not registered** (`registered: false`), meaning it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline.

### Endpoint

Network identity is also fully templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. When activated, this node would host SeaweedFS volume servers, contributing distributed, S3-compatible object storage to the cluster. This is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Services

No services are defined, detected, or planned at this time. The node is intentionally blank — a clean slate ready for workload assignment.

---

## Deployment & Wiring

### Registration & Discovery

Because `registered: false`, `worker-01` has not been onboarded into the cluster's active discovery loop. The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and expected services from `inventory.json` and `profile_infra.yaml`, merging them into a topology JSON. Until registration completes, the node will appear as **unreachable** in detection scans, which is exactly what the current drift status reflects.

To bring the node online:

1. **Set `registered: true`** in `profile_infra.yaml` once the node is physically connected and network-bootable.
2. **Populate `inventory.json`** with the actual IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker version for `worker-01`.
3. **Verify reachability** — confirm SSH access and that discovery can observe the node's role badge.

### Drift Resolution

Drift is currently `present` because the defined state says `active` but the detected state says `unreachable`. Once the node is powered on, network-booted, and reachable, the detection cycle should observe the `diskless-alpine-worker` role and clear drift. If the node is intentionally offline, the defined status should be updated to reflect that.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the following will need to be added to `profile_infra.yaml`:

- **Service definitions** — SeaweedFS volume server unit, port, and state.
- **Role promotion** — move `seaweedfs-volume` from `future` to `defined`.
- **Storage wiring** — network-attached or distributed storage backend configuration.

### Telemetry Integration

The telemetry collector (`telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose of `Cluster node.` for nodes without explicit metadata. Once `worker-01` is registered and reachable, its telemetry will flow into the topology JSON alongside `agx-orin`, `maynard-Z170N-Gaming-5`, and `orin-nano`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a machine (e.g., `worker-01.homelab.local`), including both hostname and domain suffix. |
| **S3** | Simple Storage Service — Amazon's object storage API, which has become the de facto standard for distributed object storage. SeaweedFS provides an S3-compatible layer. |
| **Drift** | The gap between what the operator *intends* (defined state) and what the machine *actually shows* (detected state). Drift means the two disagree. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files (like YAML/JSON) instead of manual setup. |
| **RAM disk** | A portion of RAM used as if it were a disk drive. Data is lost on reboot — ideal for stateless, ephemeral workloads. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large amounts of small files, with S3-compatible APIs. |
| **Stateless** | A design where a node carries no persistent data. Any state lives elsewhere (remote storage, databases) or is discarded on reboot. |
| **Telemetry** | Automated collection of metrics and status data from machines, used for monitoring, dashboards, and drift detection. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation made of three letters (e.g., PXE, S3, IaC). |

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:41 AM EST.*
