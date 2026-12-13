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

The templating approach means the wiki page and `profile_infra.yaml` never hard-code IPs, RAM sizes, or OS versions. A single inventory update propagates everywhere.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Role |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When `seaweedfs-volume` is activated, the node will host SeaweedFS volume server processes, contributing distributed, erasure-coded object storage to the cluster.

### Services

Currently empty across all three states:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

No systemd units, no Docker containers, no listening ports. The node is a blank slate.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM each time it starts. The init system and Docker availability are declared in inventory, suggesting the boot image is custom-built to include container runtime support if needed.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects node metadata and telemetry. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty)

The telemetry collector merges `profile_infra.yaml` service definitions into the expected-services list. Since `worker-01` has no defined services, its expected-services list remains empty — a clean baseline for drift detection.

### Drift Monitoring

The `state_semantics` in `profile_infra.yaml` define three layers:

| Layer | Meaning |
|---|---|
| `defined` | Operator-authored intent (authoritative) |
| `detected` | Machine-observed reality (read-only) |
| `future` | Planned work (excluded from drift) |

For `worker-01`, `defined` and `detected` both report `active` with `drift: none`. This means the discovery process confirms the node is up, reachable, and running the expected role with no unexpected services or configuration changes.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect:

- A new service entry in `profile_infra.yaml` under `worker-01.services.defined` with a SeaweedFS volume unit and port.
- Updated `expected_services` in telemetry to include the new unit.
- Persistent or semi-persistent storage requirements (volume data directories), which may conflict with the diskless model — likely resolved via attached network storage or tmpfs-backed volumes with replication.

### Playbooks & Automation

No Ansible playbooks or systemd units are currently referenced for `worker-01` in the canonical files. Deployment is handled entirely through the inventory template and network boot process. When services are added, they will follow the cluster's standard pattern: declared in `profile_infra.yaml`, provisioned via playbooks, and verified by telemetry drift checks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard for distributed file storage. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that resolves to a specific node. |
| **Drift** | The difference between what the operator *intends* (defined) and what the machine *actually runs* (detected). Zero drift = perfect alignment. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system that provides S3-compatible object storage and a POSIX-like file system. |
| **Tmpfs** | A temporary file storage facility mounted in RAM — fast but volatile; data is lost on reboot. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files rather than manual setup. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start and stop. |
| **Telemetry** | Automated collection of metrics and state data from nodes, used for monitoring and drift detection. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:36 AM EST.*
