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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the manifest.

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
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been formally onboarded into the cluster's discovery and management pipeline. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reporting.

### Roles

| Phase | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (runtime) | *(none — unreachable)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Services

No services are defined, detected, or planned in the current manifest. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This is consistent with a diskless worker that accepts workloads on demand rather than running persistent daemons.

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The root filesystem is either an NFS mount, an initrd-based tmpfs, or a RAM overlay. No local disk is required or expected.

### Cluster Integration

The node is **not yet registered** (`registered: false`). To bring it online:

1. **Inventory entry** — Add `worker-01` to `~/homelab-iac/inventory.json` with its IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
2. **Profile render** — The templated variables in `profile_infra.yaml` (`${INVENTORY.worker-01.*}`) will resolve at render time.
3. **Discovery** — Once reachable, the telemetry pipeline (`lab-runner/telemetry_payload.py`) will collect status and detect roles/services at runtime. The telemetry collector reads `inventory.json`, gathers live data, and compares it against defined intent to compute drift.
4. **Registration flag** — Flip `registered: true` in the profile once the node is confirmed reachable and reporting.

### Drift Resolution

Current drift (`defined: active` vs. `detected: unreachable`) will clear once the node is powered on, network-booted, and reachable via SSH. The telemetry system will then populate `roles.detected` and `services.detected` with observed state.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect:

- A SeaweedFS volume server process running on the node
- New entries in `services.defined` with port, unit name, and state
- Potential integration with the cluster's S3-compatible storage layer

No systemd units, ports, or Ansible playbooks are defined for this role yet — it remains in the planning phase.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol for booting a computer over the network without a local OS or disk. |
| **iPXE** | An open-source network boot firmware, an enhanced implementation of PXE. |
| **S3** | Amazon Simple Storage Service — the de facto API standard for object storage; many self-hosted systems offer S3-compatible endpoints. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lan`). |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Drift** | The divergence between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). |
| **Diskless** | A node with no local storage; it boots and runs entirely from network resources and RAM. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage and a POSIX-like file system, designed for high scalability. |
| **Init system** | The first process started at boot (PID 1) that manages all other services — e.g., systemd, OpenRC, BusyBox init. |
| **Telemetry** | Automated collection of runtime data (status, services, roles) from nodes, used to detect drift and monitor cluster health. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAM overlay** | A temporary filesystem layer in memory; data is lost on reboot, making it ideal for stateless/diskless nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:39 AM EST.*
