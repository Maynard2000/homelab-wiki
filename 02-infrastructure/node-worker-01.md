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

Because the node is diskless, the OS field resolves to an Alpine Linux netboot image. The init system and Docker availability are inventory-driven, allowing the same profile to describe both bare-metal and container-capable workers.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three endpoint values are templated from `inventory.json`, so the actual IP, port, and fully-qualified domain name are resolved at render time rather than hardcoded.

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The defined and detected roles match exactly. The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml` — it represents planned work, not current intent.

### Services

The services arrays are empty across all three states:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no services are planned yet beyond the SeaweedFS volume role.

This is consistent with a diskless worker whose primary function is to execute ephemeral workloads rather than host persistent daemons.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to pull its Alpine Linux image into RAM on each startup. The `inventory.json` entry supplies the necessary boot parameters. No local disk image or persistent root filesystem is maintained.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects telemetry from all registered nodes. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty, matching the profile)

The telemetry collector merges node metadata from the profile with live discovery data. Since `worker-01` has no services defined or detected, its telemetry payload will report an empty service list and zero loaded models.

### Drift Monitoring

The `profile_infra.yaml` schema defines three state layers:

| Layer | Meaning |
|---|---|
| `defined` | Operator-authored intent (authoritative) |
| `detected` | Machine-observed reality (read-only) |
| `future` | Planned work (excluded from drift) |

For `worker-01`, `defined` and `detected` are identical (`active`, `diskless-alpine-worker`), yielding **drift: none**. This is the ideal state — the node is doing exactly what the operator intends.

### Future: SeaweedFS Volume

The `future` role `seaweedfs-volume` suggests this node will eventually run a SeaweedFS volume server, providing distributed, S3-compatible object storage for the cluster. When this role is activated, the following will likely be added to the profile:

- A service entry (e.g., `seaweedfs-filer` or `seaweedfs-volume`) with a defined port and systemd unit.
- Updated `services.defined` and `services.detected` arrays.
- Drift monitoring for the new service.

Until then, `worker-01` remains a clean, stateless compute resource.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **iPXE** | An open-source network boot firmware, an enhanced alternative to standard PXE. |
| **S3** | Amazon Simple Storage Service — the de facto standard API for object storage; many open-source tools offer S3-compatible endpoints. |
| **Drift** | The difference between what the operator *defined* (intent) and what the machine *detected* (reality). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, e.g., `worker-01.homelab.local`. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with an S3-compatible API, often used for object storage in homelabs. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable config files (like `profile_infra.yaml`) rather than manual setup. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using three letters (e.g., PXE, S3, IaC). |
| **RAM disk** | A portion of RAM treated as a block device; diskless nodes run their entire OS here, losing all data on reboot. |
| **Systemd unit** | A service definition file used by the systemd init system to manage daemons (start, stop, enable, monitor). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:41 PM EST.*
