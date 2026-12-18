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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable and avoids hardcoding IPs, RAM sizes, or OS versions directly in the node definition.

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

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not current intent.

### Services

No services are defined, detected, or planned at this time. The node is a blank slate.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery or orchestration layer. Until registration is complete, the telemetry pipeline (`lab-runner/telemetry_payload.py`) will not collect live data from it, and the node will continue showing as `unreachable` in drift reports.

### Telemetry & Drift Detection

The telemetry system reads `inventory.json`, merges node metadata via `_merged_meta()`, and collects live telemetry when `live=True`. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty)

Because the node is unreachable, no live telemetry is gathered. The drift flag (`present`) is raised because `defined: active` does not match `detected: unreachable`.

### Bringing the Node Online

To resolve drift and register the node:

1. **Network boot** — Ensure PXE/DHCP infrastructure can reach the node and deliver the Alpine diskless image.
2. **Inventory entry** — Populate `~/homelab-iac/inventory.json` with the node's actual IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
3. **Profile render** — Run the IaC tooling to expand `${INVENTORY.worker-01.*}` templates into `profile_infra.yaml`.
4. **Registration** — Set `registered: true` in the node's YAML block once the node is reachable and verified.
5. **Service assignment** — If workloads are to be assigned, add entries under `services.defined` with `name`, `port`, `unit`, and `state` fields, following the same pattern used by other nodes (e.g., `agx-orin`'s `qdrant.service` on port `6333`).

### Port & systemd Notes

No ports or systemd units are currently assigned. When services are added, each will follow the convention established across the cluster:

- **Unit naming:** `<service>.service` (e.g., `qdrant.service`, `llama-server.service`)
- **State:** `enabled` for persistent services, `on-demand` for workload-triggered services
- **Port allocation:** Unique per node to avoid conflicts in the cluster

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, expect:

- A SeaweedFS volume server process running as a systemd unit
- A dedicated port for volume operations
- Potential integration with the cluster's S3-compatible object storage layer
- Possible dependency on network-attached storage or RAM-backed ephemeral volumes, consistent with the diskless architecture

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.homelab.local`). |
| **Drift** | A mismatch between the operator-defined desired state and the machine-observed actual state. |
| **Diskless** | A node that boots and runs entirely from network-delivered images and RAM, with no persistent local storage. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage with horizontal scalability. |
| **systemd** | The init system and service manager used by most modern Linux distributions to manage daemons and services. |
| **RAG** | Retrieval-Augmented Generation — a technique combining information retrieval with language model generation. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., PXE, IaC). |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:18 AM EST.*
