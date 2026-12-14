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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hard-coding IPs, RAM sizes, or OS versions into the manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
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

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Until registration is set to `true`, the node will not appear in topology JSON built by `telemetry_payload.py`, and its telemetry will not be collected by the `collect_telemetry()` routine.

### Roles

| Phase | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` mismatches trigger drift alerts.

### Services

No services are defined, detected, or planned in the current manifest. The telemetry pipeline (`telemetry_payload.py`) will still scan for any `expected_services` entries and merge them from the node's `services.defined` list, but since that list is empty, the node contributes no service-level telemetry.

## Deployment & Wiring

### Bringing the Node Online

Because `worker-01` is currently `unreachable` with `drift: present`, the first step is to restore connectivity and complete registration:

1. **Network boot** — Ensure the PXE/DHCP infrastructure can deliver the Alpine Linux diskless image to the node's MAC address. The node's IP and FQDN are resolved from `inventory.json`.
2. **SSH reachability** — Verify that `ssh_port` from inventory is open and the node responds. The discovery pipeline uses this to flip `detected` status from `unreachable` to `active`.
3. **Registration** — Set `registered: true` in `profile_infra.yaml` (or via the inventory source) so the node enters the active topology.

### Telemetry Integration

Once reachable, `telemetry_payload.py` will include `worker-01` in `build_topology_json()`. The script reads `inventory.json`, iterates all nodes, and merges metadata from `_merged_meta()`. Since `worker-01` has no services, its telemetry entry will show an empty `expected_services` list — useful as a heartbeat but not for service-level monitoring.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container
- A systemd unit (or equivalent for Alpine's OpenRC) to manage the process
- Network port configuration added to `services.defined` in `profile_infra.yaml`
- Connectivity to the cluster's master/topology servers for volume coordination

This would transform `worker-01` from a passive compute resource into an active participant in distributed object storage, complementing the cluster's existing inference and RAG workloads on `agx-orin` and `maynard-Z170N-Gaming-5`.

### Drift Resolution

Current drift (`defined: active` vs. `detected: unreachable`) will clear once the node is powered on, network-booted, and discovered. No manual override is needed — the discovery pipeline will reconcile automatically on the next scan cycle.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **RAM** | Random Access Memory — volatile memory; data is lost on power-off. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Drift** | A mismatch between the operator's *defined* intent and the machine's *detected* reality; signals configuration divergence. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files rather than manual setup. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files, with S3-compatible APIs. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (as opposed to systemd). |
| **Telemetry** | Automated collection of metrics and status data from running systems for monitoring and observability. |
| **Topology** | The structural map of how nodes, services, and connections relate to each other in the cluster. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages startup, shutdown, and process supervision. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:46 AM EST.*
