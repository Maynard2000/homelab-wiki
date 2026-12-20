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

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's current bare state.

---

## Configuration & Components

### Hardware & OS

Hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at deploy time from `inventory.json`. This is standard practice for diskless nodes whose hardware may change between reboots or PXE boots.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is also templated:

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the registration handshake with the cluster's discovery and telemetry systems. Compare this to `maynard-Z170N-Gaming-5` and `orin-nano`, both of which are `registered: true`. Registration is a prerequisite for the node appearing in live telemetry and for drift detection to function correctly.

### Roles

| Phase | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `seaweedfs-volume` future role signals a planned transition from a generic compute worker to a dedicated distributed storage node. SeaweedFS would provide S3-compatible object storage across the cluster, complementing existing services like Qdrant (vector DB on `agx-orin`) and llama-server inference endpoints.

### Services

No services are defined, detected, or planned in the current YAML. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This contrasts with `agx-orin`, which runs Qdrant (port 6333), raphael-rag (port 8002), and llama-server (port 8080).

---

## Deployment & Wiring

### Drift & Unreachable State

The node's `drift: present` status means the operator-defined intent (`active`) does not match observed reality (`unreachable`). This is expected for a diskless node that may be powered off or between PXE boot cycles. The `state_semantics` block in `profile_infra.yaml` clarifies:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

Since `future` roles are excluded from drift, the planned `seaweedfs-volume` role does not contribute to the current drift signal. The drift is solely because the node is defined as `active` but detected as `unreachable`.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script builds a topology JSON by reading `inventory.json`, merging metadata, and optionally collecting live telemetry. For worker-01, the telemetry pipeline would assign:

- `role_badge`: `WORKER` (default)
- `purpose`: `"Cluster node."` (default)
- `expected_services`: `[]` (empty, since no services are defined)

The script iterates over `services.defined` entries, extracting unit names or service names to build the expected services list. Since worker-01 has none, the list remains empty.

### Bringing the Node Online

To resolve drift and bring worker-01 into alignment:

1. **Power on / PXE boot** the node so it becomes reachable on the network.
2. **Complete registration** — set `registered: true` in the inventory once the node has joined the cluster.
3. **Verify discovery** — confirm that the detection pipeline picks up the node and updates `status.detected` to `active`.
4. **Assign services** — if the node is intended to run workloads, define services in `profile_infra.yaml` with appropriate ports, units, and states.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server unit (e.g., `seaweedfs-volume.service`)
- Defined port(s) for volume serving and potentially master/filer communication
- Network storage configuration (since the node is diskless, this likely means remote or RAM-backed storage)

These would be added to the `services.defined` and `services.future` arrays in the node's YAML block.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. "S3-compatible" means a system speaks the same API, so tools written for AWS S3 work against it. |
| **Drift** | The gap between what the operator *wants* (defined state) and what the machine *actually is* (detected state). Drift signals misconfiguration, downtime, or unmanaged changes. |
| **Diskless** | A machine with no local boot disk. It loads its entire operating system into RAM over the network. Rebooting wipes all state. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large amounts of small files. Provides an S3-compatible API for object storage. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Telemetry** | Automated collection of data from systems — in this case, node status, service health, and loaded models — sent to a central pipeline for monitoring. |
| **Init** | The

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:33 AM EST.*
