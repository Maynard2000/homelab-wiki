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

Hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at deploy time from `inventory.json`. This is standard practice for diskless nodes whose exact hardware may vary across re-imaging events.

| Attribute | Value |
|---|---|
| OS | Alpine Linux (diskless) |
| Init | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |

### Endpoint

The node's network identity is also templated:

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. SeaweedFS would turn this node into a distributed volume server, providing S3-compatible object storage across the cluster. Because `future` roles are excluded from drift calculations (per `state_semantics` in `profile_infra.yaml`), this planned role does not inflate the current drift metric.

### Services

No services are defined, detected, or planned at this time. The `services.defined: []` and `services.detected: []` arrays are both empty. When services are eventually added, they will follow the same pattern used on other cluster nodes — a `name`, `port`, `unit` (systemd), and `state` (enabled/disabled) — as seen on `agx-orin` (qdrant:6333, raphael-rag:8002, llama-server:8080) and `maynard-Z170N-Gaming-5` (llama-server:8080).

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the active cluster inventory or is currently offline and excluded from discovery. Contrast this with `maynard-Z170N-Gaming-5` and `orin-nano`, which are both `registered: true`.

### Telemetry & Discovery

The telemetry pipeline in `lab-runner/telemetry_payload.py` processes all nodes through `build_topology_json()`, which reads `inventory.json`, merges metadata, and collects live telemetry when `live=True`. For worker-01, the pipeline would:

1. Read the node entry from `inventory.json`.
2. Apply default metadata: `role_badge: "WORKER"`, `purpose: "Cluster node."`, `expected_services: []`.
3. Attempt to collect live telemetry — which currently fails, producing the `unreachable` detected status.

The drift detection logic compares `defined` vs. `detected` status. Since `defined: active` but `detected: unreachable`, drift is flagged as `present`. This is expected for a node that is either powered off, not yet network-booted, or missing from the discovery scan range.

### Bringing the Node Online

To resolve drift and bring worker-01 into alignment:

1. **Network boot** — Ensure PXE/DHCP is serving the Alpine diskless image to the node's MAC address.
2. **SSH reachability** — Verify the node obtains an IP and responds on `${INVENTORY.worker-01.ssh_port}`.
3. **Discovery scan** — Run the telemetry collector with `live=True` to confirm the node appears in detected state.
4. **Role assignment** — Once reachable, the detected roles should populate with `diskless-alpine-worker`, clearing drift.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A systemd unit (e.g., `seaweedfs-volume.service`) added to `services.defined`.
- A port assignment for the volume server (SeaweedFS typically uses 8080 for volume, 9333 for master).
- Network-accessible ephemeral or tmpfs-backed storage for volume data.

This would follow the Service Bringup SOP documented in `homelab-iac/docs/runbooks/service-bringup-sop.md`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot an OS over the network without a local disk. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining a network. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`). |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage with horizontal scalability. |
| **Tmpfs** | Temporary filesystem — a RAM-backed filesystem; data is lost on reboot, ideal for diskless nodes. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages services via `.service` units. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Telemetry** | Automated collection of metrics and status data from nodes for monitoring and drift detection. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:03 PM EST.*
