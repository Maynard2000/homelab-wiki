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

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. When activated, this node would host SeaweedFS volume servers, contributing distributed, S3-compatible object storage to the cluster. This would complement the existing inference-focused nodes by adding a scalable data layer.

### Services

No services are currently defined, detected, or planned at the service level. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will pick up any services added to the `defined` block and include them in topology reports automatically — it iterates over `services.defined`, extracts unit names, and appends them to the expected-services list for that node.

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been formally onboarded into the cluster's discovery and management loop. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reporting.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs. The root filesystem is mounted as a RAM disk (tmpfs or similar), ensuring no writes persist across reboots. Any persistent data must be directed to remote mounts (NFS, iSCSI, or — once the `seaweedfs-volume` role activates — SeaweedFS S3 endpoints).

### Ports & Connectivity

No service ports are currently defined for this node. Once services are added to `profile_infra.yaml`, they will follow the same pattern as other cluster nodes:

- Each service declares a `name`, `port`, `unit` (systemd unit file), and `state` (`enabled` or `on-demand`).
- The telemetry collector reads these declarations and verifies runtime state against them.

### Systemd & Init

The init system is templated (`${INVENTORY.worker-01.init}`). For Alpine Linux, this is typically **OpenRC** rather than systemd, though the profile abstracts this away. Any future services would need unit files appropriate to the detected init system.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) indicates the node is either powered off, disconnected from the network, or not yet configured for discovery. To resolve:

1. Verify physical/network connectivity.
2. Confirm PXE boot is functional and the node reaches the RAM-disk root.
3. Ensure discovery agents or telemetry probes can reach the node's IP and SSH port.
4. Once reachable, re-run discovery to update `detected` state and clear drift.

### Playbook Integration

The node's configuration is managed through `~/homelab-iac` (the IaC repo referenced in `profile_infra.yaml`). Ansible playbooks or shell scripts in that repo would handle provisioning, PXE configuration, and any future service deployment. The `inventory.json` file serves as the single source of truth for all templated values.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **S3** | Simple Storage Service (AWS) — the de facto standard API for object storage; SeaweedFS provides an S3-compatible implementation. |
| **RAM disk / tmpfs** | A portion of RAM mounted as a filesystem; data is lost on reboot, ideal for stateless/diskless nodes. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with S3-compatible object storage. |
| **OpenRC** | A dependency-based init system used by Alpine Linux, as opposed to systemd. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `worker-01.lab.local`). |
| **Telemetry** | Automated collection of runtime metrics and state from cluster nodes for monitoring and drift detection. |
| **Registered** | A flag indicating whether a node has been formally onboarded into the cluster's discovery and management pipeline. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:19 AM EST.*
