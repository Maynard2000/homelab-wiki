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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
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

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a SeaweedFS volume server that would provide distributed, S3-compatible object storage across the cluster.

### Services

No services are defined, detected, or planned at this time. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When services are added, they will follow the same pattern used on other nodes (e.g., `agx-orin`): each entry specifies a `name`, `port`, `unit` (systemd unit file), and `state` (`enabled` or `on-demand`).

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and telemetry pipeline. Registration would involve:

1. Adding the node's SSH key to the homelab control plane's authorized keys.
2. Ensuring the node's IP and FQDN are resolvable from the discovery scanner.
3. Confirming the node appears in `inventory.json` with all `${INVENTORY.worker-01.*}` variables populated.

### Drift Resolution

Drift is currently **present** because the defined state says `active` but the detected state says `unreachable`. To resolve:

- **If the node should be online:** Verify network connectivity, PXE boot configuration, and that the Alpine init process is running. Once reachable, discovery should detect the `diskless-alpine-worker` role and clear drift.
- **If the node is decommissioned:** Update `profile_infra.yaml` to set `status.defined: inactive` or remove the node entry entirely.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects telemetry from all nodes in `inventory.json`. For `worker-01`, the telemetry collector will attempt to reach the node's endpoint and report its status. Since the node is unreachable, telemetry will flag it as down. The script's `build_topology_json()` function reads the full inventory and merges metadata — `worker-01` will appear in the topology with its `WORKER` role badge and an empty `expected_services` list until services are defined.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container.
- A systemd unit (e.g., `seaweedfs-volume.service`) bound to a specific port.
- Network configuration for volume replication across cluster nodes.
- Entry in `services.defined` with `name`, `port`, `unit`, and `state: enabled`.

This would transform `worker-01` from a bare compute resource into a storage node contributing to the cluster's distributed object store.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from the network instead of a local disk. Essential for diskless nodes like `worker-01`. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry-standard interface for storing and retrieving data via HTTP. SeaweedFS provides S3-compatible storage. |
| **SeaweedFS** | An open-source distributed file system designed for storing small files at scale. It provides an S3-compatible API and supports volume replication across nodes. |
| **Drift** | A mismatch between the *defined* (operator-intended) state and the *detected* (machine-observed) state of a node. Drift signals that reality has diverged from the declarative manifest. |
| **Defined vs. Detected** | In `profile_infra.yaml`, `defined` is the operator's authoritative intent; `detected` is read-only reality refreshed by discovery. Future roles are excluded from drift calculations. |
| **Role Badge** | A label assigned to a node describing its function in the cluster (e.g., `diskless-alpine-worker`). Used by telemetry and topology tools to categorize nodes. |
| **RAM Disk / Stateless** | A system that runs entirely in volatile memory. On reboot, all state is lost — eliminating disk wear and configuration drift but requiring external storage for persistence. |
| **Init System** | The first process started at boot (PID 1) that manages all other processes. Common options include `systemd`, `OpenRC` (used by Alpine), and `runit`. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the hostname and domain suffix (e.g., `worker-01.homelab.local`). |
| **Telemetry Payload** | A structured data packet collected from nodes and sent to a central collector for monitoring, topology mapping, and health reporting. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:34 AM EST.*
