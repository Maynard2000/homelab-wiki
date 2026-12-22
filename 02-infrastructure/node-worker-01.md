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

Hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`) via variable interpolation in `profile_infra.yaml`:

| Spec | Value |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved at boot time from the inventory snapshot (last captured `2026-12-03T13:50:21Z`). The `init` and `docker` fields are tracked to ensure the node's runtime environment matches cluster expectations — particularly whether Docker is available for containerized workloads.

### Endpoint

| Field | Source |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All endpoint values are resolved from `inventory.json` at profile-render time. This keeps `profile_infra.yaml` portable across DHCP changes or network reconfigurations.

### Services

The node has **no services defined, detected, or planned** at this time:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This is by design. As a diskless worker, worker-01 is a blank slate. When services are eventually assigned, they will follow the cluster's standard pattern: a `name`, `port`, `unit` (systemd), and `state` (`enabled` or `on-demand`), as seen on other nodes like `agx-orin` (qdrant on `:6333`, raphael-rag on `:8002`, llama-server on `:8080`).

### Role Roadmap

| Phase | Role | Notes |
|---|---|---|
| Current | diskless-alpine-worker | Stateless compute |
| Future | seaweedfs-volume | Distributed object storage |

The `seaweedfs-volume` future role would transform worker-01 into a storage node running SeaweedFS, providing S3-compatible object storage across the cluster. This role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml` — only `defined` and `detected` are compared for drift.

---

## Deployment & Wiring

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node state and builds a topology JSON. For worker-01, the pipeline:

1. Reads the node entry from `inventory.json`.
2. Merges metadata — since no explicit metadata exists, it falls back to the default: `role_badge: "WORKER"`, `purpose: "Cluster node."`, `expected_services: []`.
3. Iterates over `services.defined` to populate `expected_services` — which is empty for worker-01.
4. Reports status, drift, and loaded models (none).

The `build_topology_json()` function can run in `live` mode (collecting real-time telemetry) or static mode (reading cached data). Worker-01's minimal service footprint means its telemetry payload is lightweight — just status and role metadata.

### Drift Detection

Drift is calculated by comparing `roles.defined` against `roles.detected`, and `services.defined` against `services.detected`. For worker-01:

- **Roles**: `diskless-alpine-worker` == `diskless-alpine-worker` → **no drift**
- **Services**: `[]` == `[]` → **no drift**
- **Status**: `active` == `active` → **no drift**

The `future` entries are explicitly excluded from drift calculations. This means adding `seaweedfs-volume` to the future role list won't trigger false-positive drift alerts.

### Network Boot & Diskless Operation

As a diskless node, worker-01's deployment relies on:

- **[PXE](/glossary#pxe) boot** or equivalent network boot mechanism to load Alpine Linux into [RAM](/glossary#ram).
- **Inventory resolution** — the node's hardware specs and endpoint details are injected from `inventory.json` at profile-render time, not hardcoded.
- **No persistent state** — any data written locally is ephemeral and lost on reboot. Persistent workloads must use remote storage (currently none assigned; future: [SeaweedFS](/glossary#seaweedfs)).

### Cluster Context

Worker-01 sits alongside these cluster nodes:

| Node | Role | Key Services |
|---|---|---|
| `agx-orin` | tier-2-deep-strategist | qdrant, raphael-rag, llama-server |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | llama-server |
| `orin-nano` | *(registered)* | *(see inventory)* |
| `worker-01` | diskless-alpine-worker | *(none)* |

Worker-01 is the cluster's elastic reserve — a node that can be repurposed without migration overhead.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from network rather than local storage. Used here for diskless operation. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard. SeaweedFS provides S3-compatible storage. |
| **SSH** | Secure Shell — a protocol for remote terminal access to machines over a network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`). |
| **Drift** | The difference between operator-defined intent (`defined`) and machine-observed reality (`detected`). Zero drift means the node matches its configuration. |
| **SeaweedFS** | An open-source distributed object storage system designed for horizontal scaling and high performance. Planned future role for worker-01. |
| **RAM

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:53 AM EST.*
