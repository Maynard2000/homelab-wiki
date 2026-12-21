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

Because this is a diskless Alpine node, the hardware profile is intentionally lightweight. The `init` and `docker` fields are resolved at inventory-snapshot time (current snapshot: `2026-12-03T13:50:21Z`), meaning the node's actual init system and container runtime are discovered and recorded rather than hardcoded.

### Endpoint

Network access is resolved through inventory variables:

| Field | Template Reference |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

These are not hardcoded in `profile_infra.yaml` — they pull from the central inventory, keeping the profile portable across environments.

### Services

The node has **zero defined services**, zero detected services, and zero future services in the current profile. This is by design: as a diskless worker, it is a blank-slate compute target. When workloads are assigned, they will appear in the `services.defined` block with the standard schema:

```yaml
services:
  defined:
  - name: <service-name>
    port: '<port>'
    unit: <service>.service
    state: enabled
```

The telemetry pipeline (`telemetry_payload.py`) iterates over `services.defined`, extracts unit names (falling back to service name if the unit field is empty or contains an unresolved `${` variable), and builds the `expected_services` list for monitoring.

### Role Lifecycle

| Stage | Roles |
|---|---|
| Defined (intent) | diskless-alpine-worker |
| Detected (reality) | diskless-alpine-worker |
| Future (planned) | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this role would transform worker-01 into a SeaweedFS volume server — a distributed, S3-compatible object store node.

---

## Deployment & Wiring

### Network Boot & Registration

As a diskless node, worker-01 does not have a persistent OS installation. Its deployment lifecycle follows this path:

1. **PXE/Network Boot** — The node boots Alpine Linux from a network image into [RAM](/glossary#ram).
2. **Registration** — The node is marked `registered: true` in `profile_infra.yaml`, making it visible to the inventory and telemetry systems.
3. **Discovery** — The discovery pipeline probes the node and populates `status.detected` and `roles.detected`.
4. **Drift Check** — The system compares `defined` vs. `detected` states. Currently: **no drift**.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects telemetry from all registered nodes. For worker-01, since no services are defined, the telemetry pipeline will report:

- **Role badge**: `WORKER` (default fallback)
- **Purpose**: `"Cluster node."` (default fallback)
- **Expected services**: `[]` (empty list)

The `build_topology_json()` function reads `inventory.json`, merges metadata, and produces a topology map. Worker-01 appears as a node with no service endpoints, making it a pure compute resource in the topology graph.

### Ports & Firewall

No ports are currently defined or detected on worker-01. When services are added (e.g., a future [SeaweedFS](/glossary#seaweedfs) volume server), the standard port registration pattern applies:

```yaml
- name: seaweedfs-volume
  port: '<port>'
  unit: seaweedfs-volume.service
  state: enabled
```

### Systemd & Playbooks

No systemd units are defined for worker-01 at this time. The node's `init` system is resolved from inventory (`${INVENTORY.worker-01.init}`), which for Alpine Linux is typically **OpenRC** rather than systemd. Any future service bringup should follow the **Service Bringup Standard Operating Procedure** (`homelab-iac/docs/runbooks/service-bringup-sop.md`), which governs how new services are declared, deployed, and verified across the cluster.

### Future: SeaweedFS Volume Server

The planned `seaweedfs-volume` role would require:

- A SeaweedFS volume server binary or container
- Network connectivity to other SeaweedFS masters and filers in the cluster
- Sufficient RAM for the diskless workload (data served from memory or remote backends)
- A new entry in `services.defined` with the appropriate port and unit

This role is currently in the `future` state and is **not counted in drift calculations**, so its absence causes no alerts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same API as AWS S3. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | The difference between what the operator *intends* (`defined`) and what the machine *actually is* (`detected`). Zero drift means perfect alignment. |
| **Telemetry** | Automated collection of runtime data (status, services, health) from nodes, used for monitoring and dashboards. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:20 PM EST.*
