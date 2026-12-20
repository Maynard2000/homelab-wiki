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

All hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`):

| Spec | Value (template ref) |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` (Alpine Linux) |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved at boot time from the inventory rather than being hardcoded. The OS is Alpine Linux — chosen for its minimal footprint (~5 MB base), musl libc, and busybox init, all of which reduce RAM pressure on a node that must run entirely from memory.

### Endpoint

| Field | Template Reference |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`), meaning it has not yet been onboarded into the active discovery and management pipeline. Registration would involve adding it to `inventory.json` and ensuring the telemetry collector can reach it.

### Roles

| Phase | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none — unreachable)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. SeaweedFS is a distributed object store with an S3-compatible API. When activated, worker-01 would host volume servers, contributing storage capacity to the cluster's object store layer. This role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Services

No services are defined, detected, or planned in the current configuration. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This is expected for a diskless worker — services are typically pushed by an orchestrator rather than declared locally.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless node, worker-01 relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM. The boot process typically involves:

1. **PXE request** — the node broadcasts a DHCP request, receives a boot filename.
2. **TFTP download** — the kernel and initramfs are fetched from the PXE server.
3. **RAM-based root** — Alpine loads into a tmpfs root filesystem. No persistent writes occur unless explicitly configured.
4. **Overlay or remote mount** — any needed storage is mounted remotely (NFS, iSCSI, or SeaweedFS FUSE once the future role activates).

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node state by reading `inventory.json` and probing endpoints. For worker-01, the current state is:

- **Unreachable** — the node is not responding to discovery probes.
- **Drift present** — the defined state (`active`) does not match the detected state (`unreachable`).
- **Default metadata applied** — the telemetry script assigns `role_badge: "WORKER"` and `purpose: "Cluster node."` as fallbacks when no explicit metadata is found.

To resolve drift, the node must be powered on, network-connected, and reachable via SSH on its configured port. Once reachable, the discovery pipeline should detect the `diskless-alpine-worker` role and clear the drift flag.

### Bringing the Node Online

Based on the cluster's service bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`), the general steps to activate worker-01 would be:

1. **Register** — set `registered: true` in `profile_infra.yaml` and add the node to `inventory.json`.
2. **Verify network boot** — confirm PXE server serves the correct Alpine image.
3. **Confirm reachability** — SSH into the node and verify it's running.
4. **Run discovery** — trigger the telemetry pipeline to update detected state.
5. **Validate drift clearance** — confirm `drift: none` in the next discovery cycle.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, worker-01 would run a SeaweedFS volume server process. This would require:

- A systemd unit (e.g., `seaweedfs-volume.service`) declared in `services.defined`.
- A port assignment for the volume server (typically 8080 for gRPC or 8081 for HTTP).
- Sufficient RAM for the volume server's in-memory index and write buffer.
- Network connectivity to the SeaweedFS master server for volume registration.

This role is currently in the `future` phase and excluded from drift calculations, so its absence does not trigger alerts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network before any OS is loaded. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used during PXE boot to download the kernel and initramfs. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task. The cluster has an SOP for bringing services online. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Drift signals that something has changed or a node is unreachable. |
| **TLA** | Three-Letter Acronym — any abbreviation made from the initial letters of a phrase (e.g., PXE, RAM, SSH). |
| **RAM** | Random Access Memory — volatile memory that a computer uses to run programs. On a diskless node, all operations happen in RAM. |
| **SSH**

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:16 AM EST.*
