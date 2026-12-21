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

Hardware specs are templated through the inventory variable system (`${INVENTORY.worker-01.*}`), meaning the actual model, RAM, OS, init system, and Docker availability are resolved at render time from `~/homelab-iac/inventory.json`. This keeps the profile DRY and allows hardware swaps without editing the IaC profile directly.

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is also inventory-driven:

| Field | Source Variable |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The defined and detected roles match exactly. The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml` — it represents planned work only.

### Services

No services are currently defined, detected, or planned in the `services` block. The telemetry collector (`build_topology_json`) iterates over `services.defined` entries looking for `unit` and `name` fields to populate `expected_services`; since the list is empty, worker-01 contributes no service expectations to the topology JSON.

---

## Deployment & Wiring

### Registration

The node is registered (`registered: true`) in the cluster inventory. Registration means it appears in `inventory.json` and is picked up by the discovery pipeline. The telemetry system will collect its status and include it in the topology output.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script processes all registered nodes. For worker-01, the default metadata path applies:

- **Role badge:** `WORKER`
- **Purpose:** `"Cluster node."`
- **Expected services:** `[]` (empty list, since no services are defined)

The script merges operator-defined metadata with live telemetry. Because worker-01 has no services, the `expected_services` list remains empty after processing.

### Drift Detection

Drift is calculated by comparing `defined` vs. `detected` states. For worker-01:

- **Status:** defined `active` = detected `active` → no drift
- **Roles:** defined `diskless-alpine-worker` = detected `diskless-alpine-worker` → no drift
- **Services:** both empty → no drift

The `future` state (`active`, `seaweedfs-volume`) is explicitly excluded from drift math per the state semantics rules.

### Planned Expansion: SeaweedFS Volume

The `future` role `seaweedfs-volume` signals that this node is earmarked to run a [SeaweedFS](https://github.com/seaweedfs/seaweedfs) volume server. When activated, this would:

1. Add a `seaweedfs` entry to `services.defined` with a port and systemd unit.
2. Change the detected role to include `seaweedfs-volume`.
3. Introduce persistent (or replicated) storage into the cluster's object-storage layer.

No ports, units, or configuration for this future service are defined yet — the `services.future` list is empty, indicating the planning stage has not progressed to concrete specs.

### Operational Notes

- **No [systemd](/glossary#systemd) units** are managed on this node currently.
- **No [Ansible](/glossary#ansible) playbooks** reference worker-01 in the current profile.
- **No firewall rules or port mappings** are declared.
- The node is effectively a **blank slate** — infrastructure-ready but workload-idle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means any system that speaks the same HTTP API for storing/retrieving objects. |
| **IaC** | Infrastructure as Code — managing servers and networks through declarative config files (like YAML) instead of manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including the domain, e.g., `worker-01.lab.local`. |
| **Drift** | The difference between what you *intended* a system to look like (defined) and what it *actually* looks like (detected). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files with horizontal scalability. Often used as an S3-compatible object store. |
| **Telemetry** | Automated collection of metrics and status data from systems, used for monitoring and topology mapping. |
| **State semantics** | The rules governing how `defined`, `detected`, and `future` states relate to each other — particularly that `future` is excluded from drift calculations. |
| **Systemd unit** | A service definition file used by Linux's init system to start, stop, and monitor daemons. |
| **RAM disk / stateless** | A system that stores all data in volatile memory (RAM). When powered off, all state is lost — enabling instant, clean resets. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 05:10 PM EST.*
