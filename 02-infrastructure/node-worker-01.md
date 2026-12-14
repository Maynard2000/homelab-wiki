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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hard-coding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source Template |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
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
| Detected | *(none — node unreachable)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current requirement.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically merge any `services.defined` entries into the node's `expected_services` list once they are added to the profile. The default for an unlisted node is an empty service list with a generic `WORKER` role badge and the purpose string `"Cluster node."`.

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the active discovery and management loop. Until registration is complete, the telemetry collector will report it as `unreachable`, which explains the current drift.

### Bringing the Node Online

Based on the cluster's standard workflow:

1. **Inventory entry** — Ensure `worker-01` has a complete entry in `~/homelab-iac/inventory.json` with all required keys (`ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, `docker`).
2. **Profile render** — `profile_infra.yaml` references this node; once inventory values are populated, the profile will resolve all templates.
3. **Network boot** — As a diskless Alpine node, PXE boot (or equivalent) must be configured on the network infrastructure to serve the Alpine netboot image to `worker-01`'s MAC address.
4. **Service bringup** — When services are eventually assigned, follow the **Service Bringup Standard Operating Procedure** (`homelab-iac/docs/runbooks/service-bringup-sop.md`) to define units, ports, and states in the profile before enabling them on the node.

### Drift Resolution

To clear the current drift:

- Confirm the node is powered on and network-reachable.
- Verify discovery can SSH to the node using the credentials and port defined in inventory.
- Once reachable, the `detected` status should flip to `active` and the detected roles should populate with `diskless-alpine-worker`, eliminating drift.

### Telemetry Integration

The `telemetry_payload.py` script reads `inventory.json`, merges metadata from the profile, and builds a topology JSON. `worker-01` will appear in the topology with its role badge and expected services (currently empty). No manual telemetry configuration is needed — it is fully driven by the inventory and profile files.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host on the network. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Drift signals that something has changed or is misconfigured. |
| **Diskless** | A machine with no local storage for the OS; it boots and runs entirely from RAM, fetching its image over the network. |
| **SeaweedFS** | An open-source distributed object store that provides an S3-compatible API. A `seaweedfs-volume` role would make this node store data chunks in the cluster's object storage layer. |
| **Telemetry** | Automated collection of metrics and status data from nodes, used for monitoring, dashboards, and drift detection. |
| **Inventory** | The central JSON file (`inventory.json`) that stores hardware specs, network addresses, and other per-node facts, referenced by templates in the IaC profile. |
| **IaC** | Infrastructure as Code — managing servers and network config through declarative files (YAML/JSON) rather than manual setup, enabling version control and reproducibility. |
| **State Semantics** | The convention used in `profile_infra.yaml`: *defined* = operator intent (authoritative), *detected* = machine-observed reality (read-only), *future* = planned work (excluded from drift). |

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:32 AM EST.*
