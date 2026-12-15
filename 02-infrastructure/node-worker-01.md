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

Because the node is diskless, the `init` and `docker` fields are especially important — they define how the root filesystem is assembled at boot (e.g., initramfs tooling) and whether container runtimes are available in the ephemeral image.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The node is **not registered** in the cluster registry. This means it has not completed the onboarding handshake — it won't appear in service discovery, telemetry collection, or automated orchestration until registration is performed.

### Role Definitions

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed, S3-compatible object storage to the cluster.

## Deployment & Wiring

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose of `"Cluster node."` to any node without explicit metadata. It also merges `expected_services` from the node's `services.defined` list — currently empty for `worker-01`. Until the node becomes reachable, no telemetry is collected, and the topology JSON will reflect it as unreachable.

### Bringing the Node Online

To resolve the current drift and bring `worker-01` into alignment:

1. **Network boot** — Ensure PXE/DHCP infrastructure is serving the Alpine diskless image to the node's MAC address.
2. **Registration** — Once booted, register the node in the cluster so it transitions from `registered: false` to `registered: true`.
3. **Discovery sync** — Run the discovery pass to populate `roles.detected` and `services.detected`, clearing drift.
4. **Service bringup** — Follow the `service-bringup-sop.md` runbook if deploying services (e.g., SeaweedFS volume server) onto the node.

### Ports & Services

No ports are currently defined or detected. When the `seaweedfs-volume` role is activated, expect new service entries with associated ports and systemd units to be added to `profile_infra.yaml` under `worker-01.services.defined`.

### Systemd & Playbooks

Since the node is diskless and Alpine-based, service management relies on the ephemeral init system defined in `${INVENTORY.worker-01.init}`. Any Ansible playbooks or systemd units deployed to this node must account for the stateless nature — configuration should be injected at boot (via network config, cloud-init equivalent, or a provisioning script) rather than persisted locally.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage systems. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host on the network. |
| **Drift** | A mismatch between the operator-defined desired state and the machine-observed actual state. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage with horizontal scalability. |
| **Init** | The first process started at boot (PID 1); determines how services are managed on the system. |
| **RAM disk** | A portion of volatile memory used as if it were a disk drive — data is lost on reboot. |
| **Telemetry** | Automated collection of runtime metrics and status from nodes for monitoring and topology mapping. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:52 PM EST.*
