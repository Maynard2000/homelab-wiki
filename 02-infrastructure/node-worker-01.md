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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments.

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
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is **not registered** (`registered: false`). In the cluster's state semantics, `defined` represents operator-authored intent (authoritative), while `detected` is machine-observed reality refreshed by discovery. Because the node is unregistered and unreachable, discovery cannot populate the `detected` fields, which explains the current drift.

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the state semantics in `profile_infra.yaml`. When activated, this role would transform worker-01 into a SeaweedFS volume server, contributing distributed object storage capacity to the cluster.

### Services

No services are defined, detected, or planned in the current profile. The telemetry pipeline's `_merged_meta()` function would collect any services from the node's `services.defined` list and append them to `expected_services`, but since the list is empty, the node contributes no service telemetry.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, worker-01 relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The root filesystem is either a tmpfs overlay or a network-mounted root (NFS/iSCSI). Key deployment considerations:

- **PXE/DHCP**: The node's MAC address must be registered in the DHCP/PXE server configuration to serve the correct Alpine boot image.
- **Init system**: The `${INVENTORY.worker-01.init}` template determines whether the node uses OpenRC (Alpine default) or another init system.
- **Docker**: If `${INVENTORY.worker-01.docker}` is enabled, containers can run in RAM-backed storage, but image pulls require network connectivity.

### Cluster Integration

The node participates in the cluster's telemetry and topology pipeline:

1. **Telemetry collection**: `lab-runner/telemetry_payload.py` reads `inventory.json`, builds a topology JSON, and collects live telemetry if the node is reachable.
2. **Drift detection**: The `build_topology_json()` function compares `defined` vs. `detected` states. Since worker-01 is unreachable, drift is flagged as `present`.
3. **Service bringup**: Per the Service Bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`), any future services would follow the standard bringup procedure before being added to `services.defined` in the profile.

### Resolving Drift

To clear the current drift state:

1. **Register the node** — set `registered: true` in `profile_infra.yaml`.
2. **Ensure reachability** — confirm network connectivity, SSH access, and that discovery can probe the node.
3. **Re-run discovery** — the `detected` fields will populate on the next discovery cycle, aligning with `defined` state.
4. **Verify drift clears** — `status.drift` should transition from `present` to `none`.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container image.
- Configuration pointing to the SeaweedFS master servers.
- A systemd unit (or OpenRC service) for lifecycle management.
- Network ports opened for volume server communication (data and heartbeat).

This would be added to `services.defined` in the profile with the appropriate `name`, `port`, `unit`, and `state` fields, following the same pattern used by other nodes (e.g., `qdrant.service` on port `6333`, `llama-server.service` on port `8080`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network; often paired with PXE for network booting. |
| **iPXE** | An open-source network boot firmware, an enhanced replacement for PXE, supporting HTTP and iSCSI boot. |
| **NFS** | Network File System — a protocol for accessing files over a network as if they were on local storage. |
| **iSCSI** | Internet Small Computer Systems Interface — allows block-level storage access over a network. |
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot, ideal for diskless nodes. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **Drift** | A mismatch between `defined` (intended) state and `detected` (observed) state in the cluster inventory. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using the initial letters of each word (e.g., PXE, NFS). |
| **SeaweedFS** | An open-source distributed storage system designed for handling large amounts of small files, providing S3-compatible APIs. |
| **OpenRC

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:50 AM EST.*
