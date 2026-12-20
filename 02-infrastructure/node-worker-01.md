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

All hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`) via variable substitution:

| Spec | Value (template ref) |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

The OS is Alpine Linux — chosen for its minimal base image size (~5 MB netboot), musl libc footprint, and `apk` package manager, all ideal for diskless operation. The init system and Docker availability are inventory-driven, meaning they are set per-deployment rather than hardcoded.

### Endpoint

| Field | Template Reference |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`), meaning it has not yet been onboarded into the active discovery or management plane. This is consistent with its unreachable detected status.

### Roles

| Phase | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. SeaweedFS is a distributed object store with an S3-compatible API. When activated, worker-01 would host volume servers contributing storage capacity to the cluster's object-store tier. Per the `profile_infra.yaml` state semantics, **future roles are excluded from drift calculations** — they represent planned work, not current gaps.

### Services

No services are defined, detected, or planned in the current YAML. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. The telemetry pipeline's `build_topology_json()` function iterates over defined services to build an `expected_services` list; for worker-01, this list is empty, so no service-level health checks apply.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless node, worker-01 relies on network boot (PXE/iPXE) to load its Alpine Linux kernel and initramfs into RAM. Key wiring considerations:

- **PXE/TFTP** — the node's MAC address must be registered in the DHCP/PXE server configuration to serve the correct boot image.
- **Initramfs** — the Alpine netboot image must include any drivers needed for the node's NIC and storage controller (if any).
- **Root filesystem** — runs entirely in a RAM disk (tmpfs). Any persistent data must be mounted remotely (NFS, iSCSI, or SeaweedFS FUSE once that role activates).

### Ports

No service ports are currently defined. When the `seaweedfs-volume` role is activated, the node would need to expose SeaweedFS volume server ports (typically 8080 for HTTP volume API and 9333 for the master node communication). These would be added to `services.defined` in the node YAML and wired into the cluster's firewall and service-discovery rules.

### Systemd & Init

The init system is inventory-driven (`${INVENTORY.worker-01.init}`). For Alpine Linux, this is typically **OpenRC** rather than systemd. Any future services (e.g., SeaweedFS volume server) would be configured via OpenRC init scripts or runit service definitions rather than systemd units. If Docker is enabled (`${INVENTORY.worker-01.docker}`), containerized services could bypass init-system differences by running as Docker containers with restart policies.

### Playbooks & Automation

Worker-01 is managed through the `homelab-iac` repository (`~/homelab-iac`). Its configuration lives in `profile_infra.yaml`, which references `inventory.json` as the source of truth for hardware specs and endpoint details. To bring the node online:

1. **Populate inventory** — set the `worker-01` keys in `inventory.json` (IP, SSH port, FQDN, hardware model, RAM, OS, init, Docker).
2. **Register the node** — flip `registered: true` in the node YAML once the node is reachable.
3. **Verify discovery** — run the telemetry pipeline (`lab-runner/telemetry_payload.py`) to confirm the node is detected and its roles match defined intent.
4. **Resolve drift** — once detected status aligns with defined status (`active`), drift clears.

The Service Bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`) governs any future service additions to this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **iPXE** | An open-source network boot firmware, an enhanced replacement for standard PXE, supporting HTTP and iSCSI boot. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol often used by PXE servers to deliver boot files to clients. |
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot — ideal for diskless nodes that need a clean slate every boot. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means any system that speaks the same API. |
| **SeaweedFS** | An open-source distributed object store that provides an S3-compatible API with horizontally scalable volume servers. |
| **FUSE** | Filesystem in Userspace — lets a program create a virtual filesystem without kernel modifications. SeaweedFS can mount as a FUSE filesystem. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distros, as an alternative to systemd. |
| **Drift** | A mismatch between the

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:18 PM EST.*
