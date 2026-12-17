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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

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
| Defined (intent) | `diskless-alpine-worker` |
| Detected (observed) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Services

No services are currently defined, detected, or planned in the `services` block. The node is intentionally bare — a blank slate for workload assignment.

---

## Deployment & Wiring

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which are `registered: true` and actively reporting.

### Drift & Unreachability

The `drift: present` flag combined with `detected: unreachable` tells a clear story: the operator's intent (`defined: active`) expects this node to be up and running, but discovery probes are failing. Possible causes:

- **Network boot failure** — PXE/DHCP misconfiguration or TFTP timeout.
- **Node powered off** — physical or virtual machine not running.
- **Firewall or routing** — node is up but unreachable on the management network.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects node metadata and telemetry. For `worker-01`, the default metadata assigns `role_badge: "WORKER"` and `purpose: "Cluster node."` with an empty `expected_services` list. The script merges `services.defined` entries into the expected-services list, but since `worker-01` has none, the telemetry payload will reflect a zero-service node.

### Bringing the Node Online

To resolve drift and bring `worker-01` into alignment:

1. **Verify physical/virtual power** — confirm the node is booted and network-connected.
2. **Check PXE/DHCP logs** — ensure the node received a valid boot image.
3. **Confirm SSH reachability** — test connectivity on `${INVENTORY.worker-01.ssh_port}`.
4. **Set `registered: true`** — once the node is reachable and validated, update `profile_infra.yaml` to mark it registered.
5. **Re-run discovery** — allow the telemetry pipeline to detect the node and update `detected` fields.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect:

- A SeaweedFS volume service definition added to `services.defined`.
- A dedicated port and systemd unit (e.g., `seaweedfs-volume.service`).
- Potential disk or RAM-backed storage configuration for volume data.

This would transform `worker-01` from a bare worker into a storage-contributing node, complementing the cluster's inference and strategy tiers.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **SSH** | Secure Shell — a protocol for encrypted remote login to a machine, used here for management access. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), as opposed to a short hostname. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard. SeaweedFS provides an S3-compatible layer. |
| **Drift** | The mismatch between what the operator *intends* (`defined`) and what the machine *actually shows* (`detected`). Drift signals configuration gaps or outages. |
| **Diskless** | A system with no local storage for the OS; it boots and runs entirely from RAM and network resources. |
| **SeaweedFS** | An open-source distributed file system optimized for small files, offering S3-compatible object storage. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **TFTP** | Trivial File Transfer Protocol — a simple network protocol often used by PXE to transfer boot files to diskless clients. |
| **DHCP** | Dynamic Host Configuration Protocol — the network protocol that assigns IP addresses to devices automatically, essential for diskless boot. |
| **RAM** | Random Access Memory — volatile memory; a diskless node runs entirely here, meaning all state is lost on reboot. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:11 AM EST.*
