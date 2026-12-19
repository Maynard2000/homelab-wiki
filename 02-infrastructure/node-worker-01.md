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

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been fully onboarded into the cluster's discovery and management pipeline. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which carry `registered: true` and have active detection loops.

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | diskless-alpine-worker |
| Detected (runtime) | *(none)* |
| Future (planned) | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically harvest any `expected_services` from the node's inventory entry and merge them into the topology JSON for dashboarding — but with an empty list, nothing is collected.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The root filesystem is either:

- An **initramfs overlay** that discards all writes on reboot, or
- A **remote-mounted root** (NFS, iSCSI, or similar) provided by another cluster node.

No systemd units, Docker containers, or port bindings are declared for this node in the current profile. When services are eventually assigned, they will follow the same pattern used across the cluster:

```yaml
services:
  defined:
  - name: <service-name>
    port: '<port>'
    unit: <service>.service
    state: enabled
```

### Drift Remediation

The current drift (`defined: active` vs. `detected: unreachable`) indicates the node is either powered off, disconnected from the network, or not yet PXE-booted. To resolve:

1. **Power on / PXE boot** the node and confirm it obtains an IP from DHCP.
2. **Verify SSH reachability** on the port defined in `${INVENTORY.worker-01.ssh_port}`.
3. **Re-run discovery** — the telemetry collector (`collect_telemetry()`) will update `detected` fields on the next cycle.
4. **Set `registered: true`** in `profile_infra.yaml` once the node is fully integrated.

### Playbook & IaC Integration

The node's configuration lives in `~/homelab-iac/profile_infra.yaml` under the `nodes.worker-01` key. Any Ansible playbooks or deployment scripts targeting this node will reference the templated endpoint values from `inventory.json`. The `iac_repo` path is `~/homelab-iac`, and the inventory snapshot date is `2026-12-03T13:50:21Z`.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, expect:

- A SeaweedFS volume server process running on the node.
- New port bindings and a systemd unit declared under `services.defined`.
- The node transitioning from a bare compute resource to a storage participant in the cluster's distributed object store.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **PXE/iPXE** | Extended PXE with scripting support for more flexible boot configurations. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `worker-01.lan`). |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely used as a compatibility standard. |
| **NFS** | Network File System — a protocol for mounting remote directories as local filesystems. |
| **iSCSI** | Internet Small Computer Systems Interface — block-level storage access over IP networks. |
| **RAM** | Random Access Memory — volatile memory; data is lost on power-off. |
| **Drift** | A mismatch between declared intent (`defined`) and observed reality (`detected`). |
| **Init system** | The first process started at boot (e.g., systemd, OpenRC) that manages all other services. |
| **SeaweedFS** | An open-source distributed object store designed for billions of files with S3 compatibility. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from initial letters (e.g., RAM, NFS). |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:19 PM EST.*
