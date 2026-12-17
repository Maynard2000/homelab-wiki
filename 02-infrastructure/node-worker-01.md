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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly into the node definition.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been formally onboarded into the cluster's discovery and telemetry pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which carry `registered: true` and report live telemetry.

### Roles

| Phase | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned at this time. The telemetry collector (`lab-runner/telemetry_payload.py`) will automatically merge any `services.defined` entries into the node's `expected_services` list once populated, using the `unit` field as the canonical target name.

---

## Deployment & Wiring

### Network Boot & Diskless Setup

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The root filesystem is either:

- An **initramfs overlay** that discards all writes on reboot, or
- A **network-mounted root** (NFS/iSCSI) for persistent scratch space.

No systemd units, Docker containers, or port mappings are currently declared for this node.

### Telemetry & Discovery

Because `registered: false`, the node does not appear in live telemetry collection. The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json` and merges node metadata, but unregistered nodes will show `detected: unreachable` until they are:

1. Added to the discovery scan range.
2. Reachable over SSH on the templated `ssh_port`.
3. Reporting their role badges and service states.

### Bringing the Node Online

To resolve drift and activate the node:

1. **Verify network boot** — confirm PXE/DHCP is serving the correct Alpine image to the node's MAC address.
2. **Register in inventory** — set `registered: true` in `profile_infra.yaml` once the node is reachable.
3. **Confirm discovery** — run telemetry collection and verify `detected` status flips to `active`.
4. **Assign services** — populate `services.defined` with unit names and ports as workloads are deployed.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, expect new entries in `services.defined` for the SeaweedFS volume server (typically port `8080` for the volume server, `9333` for the master). These will follow the same templated pattern used by other nodes (e.g., `maynard-Z170N-Gaming-5`'s `llama-server` on port `8080`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host on the network. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage systems like SeaweedFS. |
| **Drift** | A mismatch between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). Drift signals misconfiguration or downtime. |
| **Init** | The first process launched at boot (PID 1), responsible for starting all other services. Common inits: systemd, OpenRC, BusyBox init. |
| **SeaweedFS** | An open-source distributed object storage system designed for billions of files, offering an S3-compatible API with horizontal scalability. |
| **Telemetry** | Automated collection of runtime data (service states, loaded models, reachability) used to compare declared intent against observed reality. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual configuration. |
| **RAM disk / initramfs** | A temporary filesystem loaded into memory at boot. Writes are lost on reboot, making it ideal for stateless/diskless nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:18 PM EST.*
