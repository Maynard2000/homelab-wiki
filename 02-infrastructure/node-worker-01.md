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

All hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at deploy time from `inventory.json`. This is standard practice for diskless nodes whose exact hardware may vary across re-imaging events.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` (Alpine Linux) |
| Init | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

The node's network identity is also templated:

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` mismatches trigger drift alerts.

### Services

No services are defined, detected, or planned in the current profile. The `services` block is empty across all three states. When services are eventually added, they will follow the same schema used by other nodes (e.g., `agx-orin`): each service entry requires `name`, `port`, `unit`, and `state`.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not been formally onboarded into the cluster's discovery and management plane. Contrast with `maynard-Z170N-Gaming-5` and `orin-nano`, which are both `registered: true`.

### Drift & Reachability

The node is `unreachable` by discovery despite being `active` by definition. This drift is expected for a diskless node that may only be online during active workload execution. The telemetry pipeline will still include it in topology JSON output, assigning it the default `WORKER` badge and `"Cluster node."` purpose string via the `default()` fallback in `telemetry_payload.py`.

### Telemetry Integration

The `build_topology_json()` function reads `inventory.json`, merges metadata from `_merged_meta()`, and optionally collects live telemetry. For worker-01, the telemetry entry will reflect:

- **Role badge:** `WORKER` (default fallback)
- **Purpose:** `"Cluster node."` (default fallback)
- **Expected services:** `[]` (empty, since no services are defined)

### Bringing the Node Online

To resolve drift and register the node:

1. **Network boot** — Ensure PXE/DHCP is configured to serve the Alpine diskless image to the node's MAC address.
2. **Inventory resolution** — Populate `${INVENTORY.worker-01.*}` variables in `inventory.json` with concrete values (IP, hostname, RAM, etc.).
3. **Registration** — Set `registered: true` in the node's profile once the node is reachable and verified.
4. **Service assignment** — If deploying `seaweedfs-volume`, add service entries under `services.defined` with appropriate `name`, `port`, `unit`, and `state` fields.

### Cluster Context

| Node | Role | Status |
|---|---|---|
| `agx-orin` | edge-ai-worker | unreachable |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | active |
| `orin-nano` | *(various)* | registered |
| `worker-01` | diskless-alpine-worker | unreachable |

Worker-01 is the cluster's most minimal node — no services, no detected state, no registration. It exists as a placeholder for elastic, stateless compute that can be spun up on demand.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network instead of a local disk. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.lab.local`). |
| **Drift** | A mismatch between `defined` (intended) state and `detected` (observed) state. Indicates configuration divergence. |
| **Diskless** | A node that boots and runs entirely from RAM with no local persistent storage, typically via network boot. |
| **SeaweedFS** | An open-source distributed object storage system designed for horizontally scaling with billions of files. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, popular for containers and minimal installs. |
| **Telemetry** | Automated collection of runtime metrics and state data from cluster nodes for monitoring and drift detection. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **MAC Address** | Media Access Control address — a unique hardware identifier assigned to a network interface, used for PXE boot targeting. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:06 PM EST.*
