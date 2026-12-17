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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source Key |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Source Key |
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

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned for this node at present. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically harvest any `services.defined` entries into `expected_services` once they are added, but the list is currently empty.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not been onboarded into the active discovery and management loop. Contrast with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reporting.

### Drift & Unreachable Status

The node's `status.detected` is `unreachable` while `status.defined` is `active`. This drift is expected for an unregistered diskless node — discovery probes cannot reach it until it is powered on, PXE-booted, and network-attached. The telemetry collector (`collect_telemetry()` in `telemetry_payload.py`) will flag it as unreachable in the topology JSON until the node comes online.

### Bringing the Node Online

To resolve drift and register the node:

1. **PXE boot** — ensure the node's NIC is set to PXE boot and the DHCP/TFTP infrastructure is serving the Alpine diskless image.
2. **Network reachability** — confirm the node obtains an IP matching `${INVENTORY.worker-01.ip}` and that SSH is available on `${INVENTORY.worker-01.ssh_port}`.
3. **Register in inventory** — set `registered: true` in `profile_infra.yaml` (or via the inventory tooling) so discovery and telemetry include it.
4. **Verify detection** — run the discovery pass; `status.detected` should flip to `active` and `drift` should clear to `none`.

### Future: SeaweedFS Volume Service

When the `seaweedfs-volume` role is activated, a service entry will be added under `services.defined` with a unit name, port, and state. The telemetry pipeline will then track it alongside other cluster services. No systemd unit or port assignment exists yet — this is purely planned.

### Telemetry Integration

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json`, merges node metadata (including `role_badge` and `expected_services`), and produces a topology snapshot. `worker-01` will appear in this output with its `WORKER`-class badge and an empty service list until services are defined.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image via DHCP/TFTP. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `worker-01.lab.local`), including both hostname and domain suffix. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a de facto standard for S3-compatible storage systems like SeaweedFS. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (observed) state of a node. Drift signals that reality has diverged from the declarative manifest. |
| **Diskless** | A node with no local boot disk; the OS loads entirely into RAM over the network. Reboots are instant and stateless. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with an S3-compatible API, often used for object storage in homelab and production clusters. |
| **Telemetry** | Automated collection of runtime data (service status, reachability, loaded models) from cluster nodes for monitoring and drift detection. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **RAM** | Random Access Memory — volatile memory; data is lost on power-off, which is why diskless nodes rely on it entirely. |
| **NIC** | Network Interface Controller — the hardware component (physical or virtual) that connects a machine to the network. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:04 PM EST.*
