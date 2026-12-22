# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine intended to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data-migration concerns.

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

Defined and detected states are fully aligned — **no drift is present**. The node is reachable by discovery, and its runtime role matches the operator-authored intent. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's bare state.

---

## Configuration & Components

### Hardware

Hardware specs are templated through the inventory system, pulling values from `inventory.json` at render time:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

This templating approach keeps `profile_infra.yaml` portable — the same profile structure works across heterogeneous nodes (ARM Jetsons, x86 desktops) without hardcoding hardware details. The actual values resolve from the inventory snapshot (last captured `2026-12-03T13:50:21Z`).

### Endpoint

Network identity is likewise inventory-driven:

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | `diskless-alpine-worker` |
| Future | `seaweedfs-volume` |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When `seaweedfs-volume` is activated, the node will host SeaweedFS volume server processes, contributing distributed object storage capacity to the cluster.

### Services

No services are currently defined, detected, or planned in the immediate term. The `services` arrays are all empty:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This contrasts with other cluster nodes like `agx-orin` (running `qdrant`, `raphael-rag`, `llama-server`) or `maynard-Z170N-Gaming-5` (running `llama-server`). Worker-01 is intentionally idle — a blank slate awaiting workload assignment.

---

## Deployment & Wiring

### Network Boot

As a diskless node, `worker-01` relies on network boot infrastructure (PXE/DHCP/TFTP or iPXE) to load its Alpine Linux image into RAM. The specific boot mechanism is managed outside `profile_infra.yaml` — the profile only tracks the node's *runtime* state, not its provisioning pipeline.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node data via `build_topology_json()`. For worker-01, the pipeline:

1. Reads the node entry from `inventory.json`.
2. Merges metadata — since no explicit services are defined, the `expected_services` list remains empty.
3. Assigns the default badge `WORKER` and purpose `"Cluster node."`
4. Reports status as `active` with no drift.

### Drift Monitoring

The `state_semantics` section defines drift as the delta between `defined` (operator intent) and `detected` (observed reality). Worker-01 shows `drift: none`, meaning the discovery process confirms the node is running exactly as declared — active, with the `diskless-alpine-worker` role, and no unexpected services.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will run SeaweedFS volume server processes. This would require:

- A systemd unit (e.g., `seaweedfs-volume.service`) added to the `services.defined` block.
- Port assignments for the volume server (typically 8080 for data, 9333 for master communication).
- Network-mounted or RAM-backed storage for volume data.

No playbook or unit file exists yet — this remains a planned expansion.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. SeaweedFS provides an S3-compatible layer, meaning apps written for AWS S3 can talk to it unchanged. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including the domain suffix (e.g., `worker-01.lab.local`), as opposed to just `worker-01`. |
| **Drift** | The difference between what the operator *declared* should be running (`defined`) and what is *actually* running (`detected`). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files. It provides S3-compatible object storage and is designed for horizontal scaling. |
| **RAM disk** | A portion of system memory treated as a block device. Diskless nodes run entirely from RAM — fast, but data is lost on reboot. |
| **iPXE** | An enhanced open-source PXE implementation that supports HTTP boot, scripting, and more flexible network boot configurations. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol often used alongside PXE to deliver boot files to network-booting machines. |
| **Systemd unit** | A configuration file that tells the systemd init system how to start, stop, and manage a service (daemon) on Linux. |
| **Telemetry** | Automated collection of runtime data (status, services, hardware) from nodes, used for monitoring and drift detection. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:24 PM EST.*
