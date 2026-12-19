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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly in the node definition.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. When activated, this node would host SeaweedFS volume servers, contributing distributed, S3-compatible object storage to the cluster. This is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Services

No services are currently defined, detected, or planned in the `services` block. The node is intentionally bare — a clean slate for workload assignment.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's active discovery and management pipeline. Until registration is completed, the node will remain in `unreachable` state from the telemetry collector's perspective.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and service state. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

Because the node is unreachable, no live telemetry is collected. The `build_topology_json()` function reads from `inventory.json` and merges metadata, but without a reachable endpoint, detected fields remain empty.

### Drift Resolution

Drift is present because `defined: active` but `detected: unreachable`. To resolve:

1. **Verify network boot infrastructure** — confirm PXE/DHCP/TFTP services are operational on the network segment serving `worker-01`.
2. **Check physical connectivity** — ensure the node is powered on and connected to the correct VLAN/switch port.
3. **Validate inventory entry** — confirm `inventory.json` contains a valid IP, SSH port, and FQDN for `worker-01`.
4. **Set `registered: true`** once the node is reachable and confirmed operational.

### Planned Service: SeaweedFS Volume

When the `seaweedfs-volume` future role is activated, the deployment will require:

- A `seaweedfs` systemd unit (or Docker container) configured as a volume server.
- Network connectivity to the SeaweedFS master servers for volume registration.
- Sufficient RAM for the diskless operation model — data is served from memory or ephemeral scratch.
- Addition of the service to `profile_infra.yaml` under `services.defined` with appropriate port, unit name, and state.

### Integration with Cluster Topology

The telemetry system's `_merged_meta()` function reads node entries from `inventory.json` and cross-references them with `profile_infra.yaml` to build the expected service list. For `worker-01`, the empty `services.defined` list means no units are expected at runtime. Once services are added, the topology JSON will reflect them automatically on the next telemetry collection cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **TFTP** | Trivial File Transfer Protocol — lightweight protocol often used alongside PXE to deliver boot images. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network; essential for diskless boot. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `worker-01.homelab.local`). |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **RAM** | Random Access Memory — volatile memory; in diskless setups, the entire OS and workloads run here. |
| **Drift** | A mismatch between `defined` (intended) state and `detected` (observed) state in the homelab inventory. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage with horizontal scalability. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **VLAN** | Virtual Local Area Network — a logical network segment that can isolate traffic regardless of physical topology. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using the first letters of each word in a term. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files for services. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:31 PM EST.*
