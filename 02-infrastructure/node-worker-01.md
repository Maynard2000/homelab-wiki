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
| Status (detected) | active |
| Drift | none |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | diskless-alpine-worker |

Defined and detected states are in full alignment — no drift.

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments.

| Property | Source |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field resolves to an Alpine Linux netboot image. The init system and Docker availability are inventory-driven, allowing the same profile to describe physical or virtual workers interchangeably.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three endpoint values are templated from `inventory.json`. The telemetry system (`lab-runner/telemetry_payload.py`) reads these at collection time to build the topology map.

### Services

The node has an empty service list across all three states:

| State | Services |
|---|---|
| defined | *(none)* |
| detected | *(none)* |
| future | *(none)* |

No systemd units, no Docker containers, and no listening ports are declared. The telemetry collector's `_merged_meta()` function will still register the node with a default role badge of `WORKER` and purpose `"Cluster node."`, but `expected_services` remains an empty list.

### Role Roadmap

| State | Role |
|---|---|
| defined | diskless-alpine-worker |
| detected | diskless-alpine-worker |
| future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this role would add SeaweedFS volume server services — likely a systemd unit and a data port — to the node's service definitions.

## Deployment & Wiring

### Network Boot & Registration

As a diskless node, `worker-01` does not carry a local OS image. Bootstrapping involves:

1. **PXE boot** — the node's firmware requests an address and boot image from the network. Alpine's netboot ISO or a custom initramfs is served via TFTP/HTTP.
2. **Inventory registration** — the node is marked `registered: true` in `profile_infra.yaml`, making it visible to the telemetry pipeline and Ansible playbooks.
3. **Endpoint resolution** — IP, SSH port, and FQDN are pulled from `inventory.json` at render time, so the node is reachable by the control plane without hard-coded addresses.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects node state by:

- Reading `inventory.json` for node list and thresholds.
- Merging metadata from `_merged_meta()`, which assigns a default role badge (`WORKER`) and purpose (`"Cluster node."`) for any node not explicitly overridden.
- Building `topology.json` with live telemetry or a static snapshot.

Since `worker-01` has no services, its telemetry payload will show zero expected services and zero detected services — a clean baseline.

### Drift Monitoring

The `profile_infra.yaml` schema defines three status dimensions:

- **defined** — operator-authored intent (authoritative).
- **detected** — machine-observed reality (read-only, refreshed by discovery).
- **future** — planned work (excluded from drift calculations).

Currently, `worker-01` shows `drift: none` because defined and detected states match perfectly. Any future service additions (e.g., SeaweedFS) would first appear in `defined`, then — once deployed — in `detected`. Until both align, drift would be flagged.

### Playbook & Automation Notes

No Ansible playbooks or systemd units are currently referenced for `worker-01` in the canonical files. When the `seaweedfs-volume` role is activated, expect:

- A new service entry under `services.defined` with a unit name and port.
- A corresponding Ansible task or systemd drop-in to install and enable the SeaweedFS volume server.
- An update to `inventory.json` if new ports or configuration paths are needed.

The node's empty service list means it is safe to repurpose or reconfigure without risk of disrupting running workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network during startup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain suffix. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard. SeaweedFS provides an S3-compatible layer for self-hosted object storage. |
| **Drift** | The difference between what the operator *intends* (defined state) and what the machine *actually* reports (detected state). Zero drift means perfect alignment. |
| **RAM** | Random Access Memory — volatile memory. A diskless node runs entirely from RAM, meaning all state is lost on reboot. |
| **TFTP** | Trivial File Transfer Protocol — a simple network protocol often used during PXE boot to transfer small files like bootloaders. |
| **Init** | Initialization system — the first process started at boot (PID 1) that manages all other services. Common options include systemd, OpenRC, and BusyBox init. |
| **SeaweedFS** | An open-source distributed storage system designed for small files at scale. It provides file system, S3-compatible, and FUSE interfaces. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using exactly three letters (e.g., PXE, RAM, S3). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:35 AM EST.*
