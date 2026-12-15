# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — no hardcoded IPs, RAM sizes, or OS strings in the profile itself.

| Spec | Source Template |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

The node's network identity is also fully templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

`worker-01` is marked `registered: false` in the profile. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Compare this with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which are `registered: true` and actively reporting.

### Role Definitions

| Category | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the profile's `state_semantics` block. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Service Inventory

No services are defined, detected, or planned in the current profile:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This is consistent with a diskless worker — services are expected to be injected at boot time by the orchestration layer rather than baked into a persistent image.

---

## Deployment & Wiring

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script assigns a default role badge of `WORKER` and purpose of `"Cluster node."` to any node without explicit metadata. The `build_topology_json()` function reads `inventory.json`, merges node metadata, and collects live telemetry when available. Since `worker-01` is currently unreachable, it will appear in the topology with stale or missing telemetry data.

### Drift Resolution

The drift between `defined: active` and `detected: unreachable` needs resolution. The standard approach:

1. **Verify network reachability** — confirm the node's IP and SSH port from `inventory.json` are correct and the node is powered on.
2. **Check PXE/boot infrastructure** — a diskless node depends on network boot. Ensure the DHCP/TFTP server is serving the correct Alpine image.
3. **Re-register the node** — once reachable, set `registered: true` in the profile and re-run discovery to populate `detected` roles and services.
4. **Re-render the profile** — apply the updated `profile_infra.yaml` so the cluster's state machine reflects reality.

### Diskless Boot Considerations

Because `worker-01` has no local disk, its entire runtime depends on:

- **Network boot** (PXE/iPXE) delivering the Alpine Linux kernel and initramfs.
- **RAM sufficiency** — the node must have enough memory to hold the OS, any loaded workloads, and scratch space.
- **Remote storage access** — any persistent data (logs, configs, SeaweedFS volumes) must be mounted over the network.

If the node fails to boot, the first diagnostic step is checking the PXE infrastructure rather than the node itself.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect:

- A SeaweedFS volume server process running as a systemd unit or container.
- Network-mounted storage for volume data.
- New port definitions added to `services.defined` in the profile.
- Integration with the cluster's S3-compatible API layer.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. "S3-compatible" means a system speaks the same API for storing and retrieving objects. |
| **Drift** | A mismatch between what the operator *intends* (defined state) and what the machine *actually shows* (detected state). Drift signals configuration errors, outages, or unmanaged changes. |
| **Diskless** | A node with no local storage drive. It boots and runs entirely from RAM, fetching its OS image over the network. Rebooting wipes all state. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files. It provides an S3-compatible API and is used here as a planned storage layer. |
| **Init** | The initialization system — the first process that starts on boot and manages all other services. Common options include systemd, OpenRC (used by Alpine), and SysVinit. |
| **Telemetry** | Automated collection of metrics and status data from machines. In this homelab, `telemetry_payload.py` gathers node health and service status for the topology dashboard. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files (like YAML/JSON) rather than manual setup. The entire `homelab-iac` repo follows this pattern. |
| **RAM** | Random Access Memory — volatile, fast working memory. A diskless node uses RAM as its only storage, so capacity here directly limits what workloads can run. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:41 PM EST.*
