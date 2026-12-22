# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine intended to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data-migration concerns.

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

Defined and detected states are fully aligned — **no drift is present**. The node is reachable by discovery, and its runtime role matches the operator-authored intent. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's bare state.

---

## Configuration & Components

### Hardware

Hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`) via variable interpolation:

| Spec | Value (template ref) |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved at boot time from the inventory file rather than being hardcoded. This keeps the profile declarative and avoids stale hardware references if the physical node is swapped.

### Endpoint

| Field | Template Reference |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three are resolved from `inventory.json` at profile-render time. The node is marked `registered: true`, meaning discovery and telemetry pipelines will include it in topology scans.

### Services

The services block is intentionally empty across all three states:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no planned services yet (the `seaweedfs-volume` role is listed under `roles.future`, not `services.future`).

This is by design. Worker-01 is a raw compute slot. When a workload is assigned, the operator adds service entries following the pattern used on other nodes (e.g., `agx-orin` defines `qdrant`, `raphael-rag`, and `llama-server` with explicit ports, units, and states).

### Role Roadmap

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. This means the cluster won't flag worker-01 as drifted just because SeaweedFS isn't running yet — it's a planned expansion, not a gap.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, worker-01 relies on network boot (PXE/iPXE) to load its kernel and [initramfs](/glossary#initramfs) into [RAM](/glossary#ram). There is no local disk to partition, mount, or wear. The [init system](/glossary#init-system) and Docker availability are declared via inventory variables, suggesting the node's boot environment is configurable per-deployment.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) processes worker-01 through the standard `build_topology_json()` flow:

1. Reads `inventory.json` for node registration and endpoint data.
2. Merges metadata via `_merged_meta()`, which applies defaults (`role_badge: "WORKER"`, `purpose: "Cluster node."`) for nodes lacking explicit metadata.
3. Collects live telemetry (if `live=True`) or uses cached data.
4. Builds the expected services list by iterating `services.defined` entries, extracting `unit` or `name` fields.

Since worker-01 has no defined services, its `expected_services` list will be empty — the telemetry pipeline handles this gracefully without errors.

### Drift Detection

The cluster's drift model compares `defined` vs. `detected` states. For worker-01, both are `active` with matching roles, so drift is `none`. If the node were to go offline or report a different role, drift would surface immediately through the discovery pipeline.

### Adding Services (Future)

When workloads are assigned, follow the established pattern from `profile_infra.yaml`:

```yaml
services:
  defined:
  - name: <service-name>
    port: '<port>'
    unit: <service>.service
    state: enabled
```

Each service entry requires a `name`, `port`, `unit` (systemd unit file), and `state`. The discovery pipeline will then verify the service is `running` and populate the `detected` block automatically.

### SeaweedFS Volume (Planned)

The `seaweedfs-volume` future role suggests worker-01 will eventually run a SeaweedFS volume server, providing distributed object storage to the cluster. This would leverage the node's diskless nature — data stored in RAM-backed volumes with replication across other cluster nodes for durability. No ports, units, or configuration details are defined yet for this role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol for booting a computer over the network without a local OS or disk. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for performing a task consistently. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.lab.local`). |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from initial letters (e.g., RAM, CPU). |
| **Drift** | The difference between an operator's declared intent (`defined`) and what a machine is actually doing (`detected`). Zero drift means perfect alignment. |
| **Diskless** | A node with no local storage; it boots and runs entirely from RAM, loading its OS image over the network. |
| **SeaweedFS** | An open-source distributed object storage system designed for handling large clusters of small files with S3-compatible APIs. |
| **Init system** | The first process started at boot (PID 1) that manages all other processes — e.g., systemd, OpenRC, or BusyBox init. |
| **Telemetry** | Automated collection and reporting of metrics, status, and configuration data from nodes to a central pipeline. |
| **Inventory** | A structured JSON file (`inventory.json`) serving as the single source of truth for node endpoints, hardware specs, and configuration variables. |
| **RAM** | Random Access Memory — volatile

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:01 PM EST.*
