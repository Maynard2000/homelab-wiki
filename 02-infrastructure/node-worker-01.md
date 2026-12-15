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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hard-coding IPs, RAM sizes, or OS versions into the manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS image is delivered over the network at boot. Alpine Linux is chosen for its tiny footprint (~5 MB base), musl libc, and busybox-based userland — ideal for RAM-only operation. The `init` and `docker` fields are templated, suggesting the node may run either OpenRC (Alpine default) or a container-aware init, depending on inventory configuration.

### Endpoint & Registration

| Field | Value |
|---|---|
| Registered | `false` |
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`), which explains why discovery cannot reach it. Registration is the step that makes a node visible to the cluster's telemetry and service-management layers. Until this flag is flipped to `true` and the node is reachable on the network, it will remain in a permanent drift state — defined as `active` but detected as `unreachable`.

### Role Definitions

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is notable. SeaweedFS is a distributed object store with an S3-compatible API. When this role is activated, `worker-01` would host volume servers that store chunks across the cluster, providing redundant, horizontally-scalable blob storage. This would complement existing services like Qdrant (vector DB on `agx-orin`) by supplying the underlying object-storage layer for model artifacts, backups, or RAG document stores.

### Services

No services are currently defined, detected, or planned in the `services` block. This is consistent with a bare worker node — it provides raw compute, not application hosting. Services will be added when the `seaweedfs-volume` role is activated or when workloads are assigned.

## Deployment & Wiring

### Bringing the Node Online

Since `worker-01` is unregistered and unreachable, the first deployment step is **registration and network validation**:

1. **Set `registered: true`** in `profile_infra.yaml` (or via the inventory source).
2. **Verify network reachability** — confirm the node's IP, SSH port, and FQDN resolve correctly from the cluster's discovery host.
3. **Run discovery** — the telemetry pipeline (`lab-runner/telemetry_payload.py`) will pick up the node once it's reachable. The script's `_merged_meta()` function defaults unregistered nodes to `{"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []}`, which matches `worker-01`'s current profile.

### Telemetry Integration

The `build_topology_json()` function in `telemetry_payload.py` reads `inventory.json`, iterates over all nodes, and merges metadata. For `worker-01`, it will report:

- **Role badge:** `WORKER` (default fallback)
- **Expected services:** empty list (no services defined)
- **Topology status:** node present but unreachable

Once the node is online and running, discovery will populate the `detected` fields in `profile_infra.yaml`, resolving the drift.

### Ports & Systemd

No ports or systemd units are currently assigned. When the `seaweedfs-volume` role is activated, expect new entries in the `services.defined` block with a SeaweedFS volume server unit (e.g., `seaweedfs-volume.service`) and its associated port. The standard service bringup process follows the SOP documented in `~/homelab-iac/docs/runbooks/service-bringup-sop.md`.

### Drift Resolution Checklist

| Step | Action |
|---|---|
| 1 | Confirm physical/network connectivity |
| 2 | Set `registered: true` in inventory |
| 3 | Validate SSH access on templated port |
| 4 | Run discovery / telemetry collection |
| 5 | Verify `detected` status flips to `active` |
| 6 | Confirm drift clears to `none` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol for booting a computer over the network without a local OS or disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for blob storage. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a model retrieves relevant documents before generating a response. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`). |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. |
| **SeaweedFS** | An open-source distributed file system and object store with S3-compatible API, designed for billions of files. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and busybox — popular in containers and diskless setups. |
| **Init** | The first process started at boot (PID 1); on Alpine this is typically OpenRC. |
| **Telemetry** | Automated collection of runtime data (status, services, models) from cluster nodes for monitoring and drift detection. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable config files rather than manual processes. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:32 PM EST.*
