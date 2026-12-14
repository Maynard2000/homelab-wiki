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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model / Hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the `init` and `docker` fields are especially important — they describe how the root filesystem is assembled at boot (e.g., initramfs tooling) and whether a container runtime is baked into the boot image or pulled on first boot.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The `registered: false` flag means the node has **not yet been onboarded** into the cluster's discovery and telemetry pipeline. It exists in the declarative manifest but is not yet visible to live monitoring. This is consistent with the `detected: unreachable` status — discovery cannot reach a node that hasn't completed registration.

### Roles

| Phase | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (observed) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The single defined role is straightforward: this node is a generic diskless worker. The future role `seaweedfs-volume` would transform it into a storage node running SeaweedFS, a fast, S3-compatible distributed object store. This would be a significant architectural shift — the node would go from pure compute to compute-plus-storage, though the diskless nature means SeaweedFS volumes would still need to be backed by remote or RAM-based storage.

### Services

No services are defined, detected, or planned in the current manifest. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This is expected for a diskless worker — it provides raw compute capacity and lets higher-level orchestration decide what to run on it.

## Deployment & Wiring

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose of `"Cluster node."` to any node entry that lacks explicit metadata. It also merges defined service units into the `expected_services` list for monitoring. Since `worker-01` has no defined services, its telemetry payload will carry an empty service list — the node will appear in topology reports as a bare worker with no running units.

The `build_topology_json()` function reads `inventory.json` and produces a live or static topology map. Until `worker-01` is registered and reachable, it will appear in the topology with `unreachable` status and no detected roles or services.

### Bringing the Node Online

To resolve the current drift (`defined: active` vs. `detected: unreachable`), the node needs to:

1. **Complete PXE/network boot** — the Alpine diskless image must be served and successfully booted.
2. **Register with the cluster** — set `registered: true` in the manifest or via the onboarding process so discovery can reach it.
3. **Confirm reachability** — SSH on the configured port, then verify the node appears in telemetry with the correct role badge.

The homelab's Service Bringup SOP (`service-bringup-sop.md`) governs the process for adding services to nodes, but since `worker-01` currently has none, the immediate task is purely infrastructure-level: get the node booted, registered, and visible.

### Future: SeaweedFS Volume Node

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container in the boot image.
- A systemd unit (or equivalent) to manage the volume server process.
- Network configuration for S3-compatible API access.
- Updates to `profile_infra.yaml` under `services.defined` with the appropriate port, unit name, and state.

This would follow the same pattern used by other cluster nodes — for example, `agx-orin` defines `qdrant` on port `6333`, `raphael-rag` on port `8002`, and `llama-server` on port `8080`, each with a dedicated systemd unit.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image from a PXE server over Ethernet. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same API, so tools written for AWS S3 work against it. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including both the hostname and the domain (e.g., `worker-01.homelab.local`). |
| **Drift** | A mismatch between what the operator *intends* (defined state) and what the machine *actually shows* (detected state). Drift signals that something is misconfigured, offline, or out of sync. |
| **SeaweedFS** | An open-source distributed object store designed for high performance with many small files. It provides an S3-compatible API and is often used in homelabs as a lightweight alternative to MinIO or Ceph. |
| **Init (system)** | The first process that starts on a Linux system (PID 1). It manages all other processes. Common init systems include systemd, OpenRC (used by Alpine), and SysVinit. |
| **IaC** | Infrastructure as Code — the practice of declaring server and network configurations in version-controlled files (like YAML or JSON) rather than configuring machines by

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:04 AM EST.*
