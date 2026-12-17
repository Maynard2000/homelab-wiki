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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly in the IaC profile.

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

### Roles

| State | Role(s) |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned for this node at present. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically merge any services added to the `defined` block into the node's `expected_services` list during topology builds, so adding a service to the YAML is sufficient to propagate it downstream.

---

## Deployment & Wiring

### Registration State

The node is currently **unregistered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management plane. To bring it online:

1. **Network boot** — Configure PXE/DHCP to serve the Alpine Linux diskless image to the node's MAC address.
2. **Inventory entry** — Ensure `inventory.json` contains a `worker-01` key with `ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, and `docker` fields populated.
3. **Profile render** — Run the IaC pipeline to expand `${INVENTORY.worker-01.*}` templates into `profile_infra.yaml`.
4. **Discovery** — Once reachable, the discovery agent should flip `detected` status from `unreachable` to `active` and populate `roles.detected` with `diskless-alpine-worker`, clearing drift.

### Ports & systemd

No ports or systemd units are currently assigned. When services are added (e.g., a SeaweedFS volume agent), they will follow the pattern used by other cluster nodes:

- Each service gets a `name`, `port`, `unit` (systemd unit file), and `state` (`enabled` or `on-demand`).
- The telemetry collector reads these definitions and verifies runtime state against them.

### Drift Resolution

Drift is present because `defined: active` but `detected: unreachable`. The standard resolution path:

1. Verify physical/network connectivity to the node.
2. Confirm PXE boot infrastructure is serving the correct image.
3. Check that the node's SSH daemon is running and reachable on the configured port.
4. Re-run discovery to update `detected` state.

Once the node boots and becomes reachable, drift should clear automatically on the next discovery cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files rather than manual setup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely used as a standard for distributed storage systems. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host on a network. |
| **Drift** | A mismatch between what the operator *intends* (defined state) and what the machine *actually reports* (detected state). |
| **SeaweedFS** | An open-source distributed object store designed for small files at scale, often used as an S3-compatible alternative. |
| **systemd** | The init system and service manager used by most modern Linux distributions; manages daemons via unit files. |
| **RAM disk** | A portion of RAM treated as a block device — fast, volatile storage that vanishes on reboot. |
| **Telemetry** | Automated collection of runtime metrics and state data from cluster nodes for monitoring and drift detection. |
| **State semantics** | The convention used in `profile_infra.yaml`: *defined* = operator intent, *detected* = observed reality, *future* = planned work (excluded from drift). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:13 PM EST.*
