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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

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

### Role Definitions

| Category | Roles |
|---|---|
| **Defined** (intent) | `diskless-alpine-worker` |
| **Detected** (runtime) | *(none — node unreachable)* |
| **Future** (planned) | `seaweedfs-volume` |

Per the `state_semantics` block in `profile_infra.yaml`:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

Because the node is unreachable, the detected role list is empty. This is expected for a node that is either powered off, not yet PXE-booted, or not yet network-reachable from the discovery agent.

### Services

The node has **no services defined, detected, or planned** at this time. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This contrasts with peer nodes like `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server` on port 8080).

---

## Deployment & Wiring

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been formally onboarded into the cluster's active management plane. Contrast this with `maynard-Z170N-Gaming-5` and `orin-nano`, which are both `registered: true`.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) reads `inventory.json` to build a topology map. For each node, it merges metadata including `role_badge`, `purpose`, and `expected_services`. The default metadata for a worker-class node is:

```python
{"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []}
```

Since `worker-01` has no defined services, its expected-services list will be empty in telemetry payloads. The `build_topology_json()` function will include the node in the topology output as long as `inventory.json` exists, but live telemetry collection will fail to reach it (status: `unreachable`).

### Bringing the Node Online

To resolve the current drift and bring `worker-01` into alignment:

1. **Network boot** — ensure PXE/DHCP is configured so the node can boot its Alpine Linux image.
2. **Inventory registration** — set `registered: true` in `profile_infra.yaml` once the node is reachable.
3. **Discovery refresh** — allow the discovery agent to detect the node's roles and services, populating the `detected` arrays.
4. **Drift reconciliation** — once detected state matches defined state, drift should clear to `none`.

### Future: SeaweedFS Volume Role

The `future` role of `seaweedfs-volume` suggests this node will eventually run a SeaweedFS volume server, providing distributed, S3-compatible object storage. When activated, this would require:

- A new service entry under `services.defined` with the SeaweedFS volume unit name and port.
- Network configuration for volume replication across cluster nodes.
- Persistent or semi-persistent storage considerations (which may conflict with the diskless design — likely requiring a mounted remote volume or tmpfs-backed ephemeral storage).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.homelab.local`) that uniquely identifies a host on the network. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for compatible storage systems like SeaweedFS. |
| **Drift** | The mismatch between what the operator *intends* (defined state) and what the machine *actually shows* (detected state). |
| **Diskless** | A node with no local boot disk; the OS is loaded over the network and runs in RAM. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system with an S3-compatible API. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files rather than manual configuration. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three characters (e.g., PXE, S3, IaC). |

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:17 AM EST.*
