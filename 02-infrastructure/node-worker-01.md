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

All hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`) via variable substitution. The node's model, RAM, OS, init system, and Docker availability are resolved at profile-render time:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

The OS is Alpine Linux — chosen for its minimal base image size (~5 MB netboot), musl libc footprint, and `apk` package manager, all ideal for diskless operation where every megabyte of RAM matters.

### Endpoint

| Field | Source Variable |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`) in the inventory, meaning it has not yet been onboarded into the managed fleet. Registration would populate these endpoint variables and make the node discoverable by the telemetry and discovery pipelines.

### Roles

| Phase | Role(s) |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition into a **SeaweedFS volume server** — a distributed, S3-compatible object store. This would leverage the node's ephemeral storage for high-throughput, replicated blob storage across the cluster. Per the `state_semantics` in `profile_infra.yaml`, future roles are **excluded from drift calculations**, so the current drift is driven solely by the defined-vs-detected gap, not by the planned seaweedfs role.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When services are added, they will follow the standard schema used across the cluster:

```yaml
services:
  defined:
  - name: <service-name>
    port: '<port>'
    unit: <service>.service
    state: enabled
```

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux kernel and initramfs into RAM. The typical boot sequence:

1. **PXE request** — node broadcasts DHCP, receives IP and boot filename.
2. **TFTP download** — kernel and initramfs fetched from the PXE server.
3. **Initramfs** — Alpine's initramfs mounts a root filesystem via NFS, iSCSI, or tmpfs.
4. **Handoff** — `rc` scripts or a minimal init system brings up networking and any configured services.

Because the node runs entirely in RAM, all state is lost on reboot. Any persistent data must be written to remote storage (e.g., the planned SeaweedFS volume server or an NFS mount).

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node status via `build_topology_json()`, which reads `inventory.json` and merges metadata. For `worker-01`, the pipeline currently reports:

- **Status**: `unreachable` — the node is not responding to discovery probes.
- **Role badge**: `WORKER` (default fallback for nodes without explicit metadata).
- **Expected services**: empty list, since `services.defined` is `[]`.

The drift detection compares `status.defined` (`active`) against `status.detected` (`unreachable`), flagging drift as `present`. Resolving this requires either bringing the node online or updating the defined status to reflect its actual state.

### Registration & Onboarding

To bring `worker-01` into the managed fleet:

1. **Populate inventory variables** — set `INVENTORY.worker-01.ip`, `.ssh_port`, `.fqdn`, `.hardware`, `.ram_gb`, `.os`, `.init`, `.docker` in `inventory.json`.
2. **Set `registered: true`** — flip the registration flag in `profile_infra.yaml`.
3. **Verify discovery** — confirm the telemetry pipeline detects the node and reports its roles and services.
4. **Resolve drift** — ensure `status.detected` aligns with `status.defined` once the node is reachable.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will run a SeaweedFS volume server process, exposing an S3-compatible API. This would require:

- A systemd unit (e.g., `seaweedfs-volume.service`) added to `services.defined`.
- Port configuration for the volume server (typically `8080` for S3 API, `8081` for filer).
- Persistent or replicated storage configuration to survive reboots.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **TFTP** | Trivial File Transfer Protocol — a simple, lightweight file-transfer protocol used during PXE boot to download the kernel and initramfs. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same API, so tools written for AWS S3 work against it. |
| **RAM** | Random-Access Memory — the volatile working memory of a computer. Data in RAM is lost when power is cut. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:33 PM EST.*
