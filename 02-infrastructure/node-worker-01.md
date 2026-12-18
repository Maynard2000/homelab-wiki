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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has **not yet been onboarded** into the active cluster management pipeline — it exists in the inventory as a planned or newly-added node but has not completed the registration handshake (e.g., joining a container orchestrator, enrolling in configuration management, or being added to the discovery/telemetry loop).

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. It represents planned work — a SeaweedFS volume server that would provide distributed, S3-compatible object storage across the cluster.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This is consistent with a diskless worker that has not yet been provisioned with workloads.

---

## Deployment & Wiring

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` to any node without explicit metadata. It also iterates over `services.defined` entries to build an `expected_services` list — for `worker-01`, this list is empty since no services are declared.

Because the node is `registered: false` and `detected: unreachable`, it will not appear in live telemetry collections. The `build_topology_json()` function reads from `inventory.json` and merges metadata, but unreachable nodes will show stale or missing runtime data.

### Drift Resolution

Drift is currently **present** because:

- **Defined** status is `active` (operator intent says the node should be running).
- **Detected** status is `unreachable` (discovery cannot confirm the node is up).
- **Detected** roles are empty (no runtime role confirmation).

To resolve drift, the node must:

1. Complete network boot and reach the cluster network.
2. Be reachable via SSH on the configured `${INVENTORY.worker-01.ssh_port}`.
3. Be picked up by the discovery process so `detected` status updates to `active`.
4. Report its role badge so `detected` roles align with `defined` roles.

### Planned Expansion: SeaweedFS

When the `seaweedfs-volume` future role is activated, the node will need:

- A SeaweedFS volume server binary or container.
- Network-accessible storage targets (the diskless design means data lives elsewhere).
- Service definitions added to `services.defined` with appropriate port, unit, and state fields.
- Registration flipped to `true` once the node is fully onboarded.

### Bringing the Node Online

Per the cluster's Service Bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`), any new service or node activation follows a standard procedure. For `worker-01`, the immediate action items are:

1. Verify PXE/network boot configuration.
2. Confirm IP assignment matches `${INVENTORY.worker-01.ip}`.
3. Ensure SSH access is functional.
4. Run discovery to update `detected` state.
5. Flip `registered` to `true` in the profile once confirmed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image over Ethernet/TCP. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing/retrieving objects. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | A mismatch between what the operator *intends* (defined state) and what the machine *actually shows* (detected state). Drift signals misconfiguration, downtime, or unmanaged changes. |
| **Diskless** | A machine with no local storage for the OS. It boots over the network and runs in RAM, making it stateless and easy to replace. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files. Provides an S3-compatible API and horizontal scalability. |
| **Telemetry** | Automated collection of runtime data (status, metrics, service states) from nodes, used for monitoring and drift detection. |
| **IaC** | Infrastructure as Code — managing servers and networks through declarative config files (like YAML) rather than manual setup. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., PXE, S3, FQDN). |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:49 AM EST.*
