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

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime.

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS image is delivered via network boot. Alpine Linux is chosen for its tiny footprint (~5 MB netboot image), musl libc, and minimal package surface — ideal for a RAM-resident workload runner.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The `registered: false` flag means the node has not yet completed its onboarding handshake with the cluster's discovery and telemetry pipeline. Until registration is complete, the telemetry collector (`lab-runner/telemetry_payload.py`) will not receive heartbeats from this node, which explains the `detected: unreachable` status.

### Roles

| Phase | Role | Notes |
|---|---|---|
| Defined | `diskless-alpine-worker` | Current intent |
| Detected | *(none)* | No runtime observation |
| Future | `seaweedfs-volume` | Planned S3 layer |

The `seaweedfs-volume` future role signals that this node will eventually host SeaweedFS volume servers, providing distributed, erasure-coded object storage for the cluster. This would complement existing services like Qdrant (vector DB on `agx-orin`) by supplying a durable, S3-compatible backing store.

### Services

No services are currently defined, detected, or planned in the `services` block. The node is intentionally blank — a clean slate awaiting workload assignment. When services are added, they will follow the same declarative pattern used on other nodes (e.g., `agx-orin` defines `qdrant`, `raphael-rag`, and `llama-server` with explicit ports, systemd units, and states).

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on PXE boot (or equivalent network boot mechanism) to load its Alpine Linux kernel and initramfs into RAM. The provisioning flow is:

1. **PXE/DHCP** — node requests an IP and boot image from the network.
2. **Kernel + initramfs load** — Alpine netboot image is fetched and loaded into RAM.
3. **Init system starts** — the init system (templated via `${INVENTORY.worker-01.init}`) takes over.
4. **Registration** — the node contacts the cluster's discovery endpoint to set `registered: true`.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and merges it with live telemetry. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

The telemetry collector iterates over `services.defined` entries, extracting unit names or service names to build the expected-services list. Since `worker-01` has no defined services, this list remains empty.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) indicates the node is either powered off, not yet network-booted, or has a connectivity issue. To resolve:

1. **Power on / PXE boot** the node and confirm it obtains an IP.
2. **Verify SSH reachability** on the configured `${INVENTORY.worker-01.ssh_port}`.
3. **Complete registration** so the discovery pipeline can observe the node's runtime state.
4. **Re-run telemetry collection** — once reachable, `detected` status should update to `active` and drift should clear to `none`.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container.
- A systemd unit (e.g., `seaweedfs-volume.service`) declared in `profile_infra.yaml`.
- A port assignment for the volume server's gRPC and HTTP endpoints.
- Network connectivity to the cluster's master server for volume allocation and heartbeats.

These additions will follow the standard service declaration pattern already established on `agx-orin` and `maynard-Z170N-Gaming-5`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network before any OS is loaded. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same API as AWS S3. |
| **RAM** | Random-Access Memory — volatile, fast memory. A diskless node runs entirely from RAM; all state is lost on reboot. |
| **SSH** | Secure Shell — a protocol for encrypted remote login to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Drift signals that reality has diverged from the operator's plan. |
| **SeaweedFS** | An open-source distributed storage system designed for large-scale small files. It provides an S3-compatible API and is often used as a scalable object store in homelab and production clusters. |
| **Init system** | The first process that starts on boot

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:49 PM EST.*
