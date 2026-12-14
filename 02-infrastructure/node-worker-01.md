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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

The node is **not yet registered** (`registered: false`), meaning it has not completed the cluster onboarding handshake. Registration is the prerequisite for discovery, telemetry collection, and drift detection to function.

### Endpoint

| Field | Template |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three values are inventory-driven. Until `inventory.json` is populated with concrete values for `worker-01`, the node cannot be reached by the telemetry collector (`lab-runner/telemetry_payload.py`) or by discovery probes.

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Services

No services are defined, detected, or planned in the current manifest. This is consistent with a diskless worker — services are typically pushed at boot time via init scripts or container orchestration rather than declared statically.

## Deployment & Wiring

### Registration & Onboarding

Because `registered: false`, the node has not been onboarded. The typical flow:

1. **PXE boot** — the node's firmware requests an address via DHCP, fetches a bootloader, and loads Alpine Linux into a RAM disk (tmpfs).
2. **Inventory population** — add `worker-01` entries to `~/homelab-iac/inventory.json` with concrete IP, SSH port, FQDN, hardware model, RAM, OS, init, and Docker fields.
3. **Profile render** — `profile_infra.yaml` resolves all `${INVENTORY.worker-01.*}` templates against the populated inventory.
4. **Registration flag** — set `registered: true` in the node's YAML block to signal the cluster that onboarding is complete.
5. **Discovery probe** — the telemetry collector (`lab-runner/telemetry_payload.py`) begins polling the node's SSH endpoint. The `build_topology_json()` function reads `inventory.json`, collects live telemetry, and merges it with metadata from `_merged_meta()`.

### Telemetry Integration

The telemetry payload builder defaults a node's role badge to `WORKER` with purpose `"Cluster node."` and an empty `expected_services` list. It then iterates over any `services.defined` entries, extracting unit names or service names (skipping unresolved templates that start with `${`). For `worker-01`, this loop produces no additions since `services.defined` is empty.

### Drift Resolution

Current drift is **present** because the defined state says `active` but the detected state says `unreachable`. To resolve:

- Ensure the node is powered on and network-reachable.
- Verify SSH connectivity on the configured port.
- Confirm the telemetry collector can reach the node's IP.
- Once reachable, the next discovery cycle should update `detected` to `active` and populate `roles.detected` with `diskless-alpine-worker`.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect:

- A SeaweedFS volume server process running on the node.
- New entries in `services.defined` with a port, unit name, and state.
- Persistent or semi-persistent storage mounted for volume data (even on a diskless node, this could be a remote volume or tmpfs-backed ephemeral store).
- Integration with the cluster's S3-compatible API layer.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network instead of a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.homelab.local`) identifying a specific host. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object stores. |
| **RAM** | Random Access Memory — volatile memory; a diskless node runs entirely from RAM. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **tmpfs** | Temporary File System — a RAM-backed filesystem; data is lost on reboot. |
| **Drift** | A mismatch between the operator-defined desired state and the machine-observed actual state. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **SeaweedFS** | An open-source distributed object storage system designed for horizontal scalability and small-file performance. |
| **Telemetry** | Automated collection of runtime data (status, services, models) from cluster nodes for monitoring and drift detection. |
| **Init** | The first process started at boot (e.g., systemd, OpenRC, BusyBox init) that manages all other services. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:15 PM EST.*
