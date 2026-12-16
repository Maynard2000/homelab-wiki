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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly in the manifest.

| Spec | Source |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the `init` and `docker` fields are particularly important — they define how the node boots and whether container runtimes are available in the RAM-based root filesystem.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is marked `registered: false`, meaning it has not yet been formally onboarded into the cluster's discovery and management plane. This is consistent with its `unreachable` detected status — the cluster knows the node *should* exist (defined intent) but cannot currently observe it.

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Services

No services are defined, detected, or planned in the current manifest. The node is a blank slate — no systemd units, no Docker containers, no listening ports.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM. The provisioning flow works as follows:

1. **PXE boot** — the node's NIC requests an IP via DHCP and fetches a boot image from the PXE server.
2. **RAM-based root** — Alpine loads entirely into memory; no local disk is touched.
3. **Registration** — once booted, the node should register itself with the cluster's discovery service, updating its `detected` status from `unreachable` to `active`.

### Resolving Drift

The current drift (`defined: active` vs. `detected: unreachable`) indicates the node is either powered off, misconfigured on the network, or not yet PXE-bootable. Remediation steps:

1. Verify physical power and network connectivity.
2. Confirm PXE/DHCP infrastructure is serving the correct Alpine image for this node's MAC address.
3. Once the node boots and reaches the cluster, re-run discovery to clear drift.

### Telemetry

The `lab-runner/telemetry_payload.py` script assigns a default role badge of `WORKER` and purpose of `"Cluster node."` to nodes without explicit metadata. Since `worker-01` has no detected services, its telemetry payload will reflect an empty `expected_services` list. The topology builder (`build_topology_json`) reads from `inventory.json` and merges node metadata — `worker-01` will appear in the topology graph but with no live service endpoints until it becomes reachable.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container in the boot image.
- Network connectivity to the SeaweedFS master servers for volume registration.
- Sufficient RAM to buffer volume operations (diskless nodes are RAM-bound).
- A systemd unit or init script to start the volume server on boot.

These changes would be reflected in `profile_infra.yaml` under `services.defined` and `roles.defined` once the operator authors the intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. The node downloads its OS image over the network during startup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), including both hostname and domain. |
| **Drift** | A mismatch between the operator's *defined* intent (what should be running) and the *detected* reality (what is actually observed). Drift signals misconfiguration, downtime, or unmanaged changes. |
| **SeaweedFS** | An open-source distributed object storage system designed for handling large amounts of small files. It provides an S3-compatible API and scales horizontally across many volume servers. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry-standard interface for storing and retrieving data objects over HTTP. |
| **RAM-based root** | A computing setup where the entire operating system runs in volatile memory (RAM) rather than on a persistent disk. Rebooting clears all state. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (like `profile_infra.yaml`) rather than manual processes. |
| **Systemd unit** | A service definition file used by the systemd init system on Linux to control how a program starts, stops, and restarts. |
| **Telemetry** | Automated collection and transmission of data (metrics, status, logs) from remote nodes to a central monitoring system. |
| **State semantics** | The rules governing how `defined`, `detected`, and `future` states interact — defined is authoritative intent, detected is observed reality, and future is excluded from drift calculations. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:11 AM EST.*
