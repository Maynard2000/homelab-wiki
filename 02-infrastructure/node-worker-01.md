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

Hardware specs are parameterized through the inventory variable system (`${INVENTORY.worker-01.*}`), meaning the actual model, RAM, OS, init system, and Docker availability are resolved at deploy time from `~/homelab-iac/inventory.json`. This keeps `profile_infra.yaml` portable across hardware revisions.

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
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

### Services

The services block is intentionally empty across all three states:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no services are planned in the immediate roadmap, though the `seaweedfs-volume` role hints at a future seaweedfs service definition.

### Role Roadmap

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `seaweedfs-volume` future role signals a planned transition from a generic worker to a **distributed storage node** running SeaweedFS. When activated, this would involve defining a `seaweedfs` service entry (volume server port, systemd unit, enabled state) in `profile_infra.yaml` and provisioning the node with persistent or replicated storage backends.

---

## Deployment & Wiring

### Inventory Registration

`worker-01` is registered (`registered: true`) in the cluster inventory. Its entry in `profile_infra.yaml` follows the same schema as all other nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`), ensuring uniform tooling across the fleet.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node state and merges it with metadata. For worker-01, the pipeline:

1. Reads the node's `services.defined` list (currently empty).
2. Extracts any `unit` or `name` fields to build an `expected_services` list.
3. Since no services are defined, the expected services list remains empty.
4. Assigns the default role badge `WORKER` and purpose `"Cluster node."`

The `build_topology_json()` function reads `inventory.json`, collects telemetry (live or cached), and produces a topology map. Worker-01 appears in this topology as an active, service-free node.

### Drift Monitoring

Drift is calculated by comparing `defined` vs. `detected` states. For worker-01:

- **Roles:** defined matches detected → no drift.
- **Status:** both `active` → no drift.
- **Services:** both empty → no drift.

The `future` state (`seaweedfs-volume`) is explicitly excluded from drift calculations per the schema's `state_semantics`, so the planned role does not trigger false positives.

### Network Boot & Diskless Operation

As a diskless Alpine node, worker-01 relies on network boot (PXE/iPXE) to load its kernel and [initramfs](/glossary#initramfs) into [RAM](/glossary#ram). The root filesystem is either:

- A **[tmpfs](/glossary#tmpfs)** overlay (fully ephemeral), or
- A **network-mounted root** (NFS/iSCSI) for persistent scratch space.

No [systemd](/glossary#systemd) units or [Docker](/glossary#docker) containers are currently configured, so the node boots to a minimal shell or a lightweight supervisor waiting for workload assignment.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the deployment will likely involve:

1. Adding a `seaweedfs` service entry to `profile_infra.yaml` under `worker-01.services.defined` with the volume server port, systemd unit name, and `state: enabled`.
2. Provisioning storage backends (local SSD, network-attached, or replicated).
3. Updating the telemetry pipeline to detect the seaweedfs process and report its status.
4. Ensuring the diskless boot image includes the seaweedfs binary or a mechanism to fetch it at boot.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing and retrieving objects. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution on a machine over a network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain suffix. |
| **Drift** | The difference between what the operator *intends* a system to look like (defined) and what it *actually* looks like (detected). Zero drift means intent and reality match. |
| **Defined / Detected / Future** | Three-state model used in `profile_infra.yaml`: **defined** = operator-authored intent; **detected** = machine-observed reality; **future** = planned work excluded from drift checks. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system designed for large amounts of small files. It provides an S3-compatible API and is often used in homelabs for object storage. |
| **Tmpfs** | A temporary filesystem stored in RAM. Data is lost on reboot, making it ideal for diskless, stateless nodes.

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:34 AM EST.*
