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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly into the declarative profile.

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
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Compare this to `maynard-Z170N-Gaming-5` and `orin-nano`, which are both `registered: true` and actively reporting.

### Roles

| Phase | Roles |
|---|---|
| Defined (intent) | diskless-alpine-worker |
| Detected (observed) | *(none)* |
| Future (planned) | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a future SeaweedFS volume server that would turn `worker-01` into a distributed storage node alongside its compute duties.

### Services

No services are defined, detected, or planned in the current profile. The `services` block is empty across all three phases (`defined`, `detected`, `future`). This is consistent with a diskless worker that boots to a minimal shell and accepts workloads on demand rather than running persistent daemons.

---

## Deployment & Wiring

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) reads `inventory.json` and builds a topology map. For each node, it merges metadata including `role_badge`, `purpose`, and `expected_services`. The default payload for a worker-class node is:

```python
default(host, {
    "role_badge": "WORKER",
    "purpose": "Cluster node.",
    "expected_services": []
})
```

Because `worker-01` has no defined services, its `expected_services` list remains empty. The telemetry collector will flag the node as unreachable if it cannot reach the endpoint defined in `inventory.json`.

### Bringing the Node Online

Since `worker-01` is currently unreachable and unregistered, the following steps are needed:

1. **Network boot** — Ensure PXE/DHCP infrastructure serves the Alpine diskless image to the node's MAC address.
2. **Inventory entry** — Populate `~/homelab-iac/inventory.json` with the node's IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
3. **Registration** — Set `registered: true` in `profile_infra.yaml` once the node is reachable and verified.
4. **Discovery validation** — Run the telemetry collector in live mode (`build_topology_json(live=True)`) to confirm the node appears in the topology with its expected role badge.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container deployed at boot (via initramfs or network-mounted overlay).
- A defined service entry in `profile_infra.yaml` with port, unit name, and state.
- Network connectivity to the SeaweedFS master node for volume registration and heartbeats.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) will clear once the node is powered on, network-booted, and reachable by the discovery pipeline. No manual drift override is needed — the system will reconcile automatically on the next telemetry cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain suffix. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same API for storing and retrieving objects. |
| **Drift** | The gap between what the operator *intends* (defined state) and what the machine *actually shows* (detected state). Drift signals misconfiguration, downtime, or unmanaged changes. |
| **RAM disk / diskless** | A machine that runs entirely from volatile memory with no local storage. All persistent data lives elsewhere (network storage, remote databases). Rebooting wipes all local state. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files. It provides an S3-compatible API and is often used for object storage in homelabs and cloud-native setups. |
| **IaC** | Infrastructure as Code — the practice of declaring server configurations, network settings, and service definitions in version-controlled files (like YAML or JSON) rather than configuring machines by hand. |
| **Telemetry** | Automated collection of metrics and status data from machines. In this homelab, telemetry gathers service states, loaded models, and reachability to build a live topology map. |
| **Init system** | The first process started at boot (PID 1) that manages all other processes. Common examples: `systemd`, `OpenRC` (used by Alpine), `sysvinit`. |
| **Role badge** | A short label assigned to a node describing its primary function in the cluster (e.g., `diskless-alpine-worker`, `edge-ai-worker`). Used

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:06 AM EST.*
