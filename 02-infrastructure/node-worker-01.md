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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs or hardware details into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because `worker-01` is diskless, the `init` and `docker` fields are especially important — they define how the node bootstraps its runtime environment from a network-served root filesystem. Alpine Linux typically uses OpenRC or BusyBox init, and a diskless setup means the init system must mount an initramfs or NFS root before any services can start.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The node is **not registered** in the cluster's active registry. This aligns with its `unreachable` detected status — discovery tooling cannot confirm its presence because it either hasn't been provisioned yet or is currently offline. Registration would flip to `true` once the node successfully completes its first boot and reports in.

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. When activated, this node would run a SeaweedFS volume server, contributing distributed, S3-compatible object storage to the cluster. This is a natural fit for a diskless node — SeaweedFS volumes can be backed by remote or ephemeral storage, and the node's stateless nature means volume data can be replicated or rebuilt without concern for local persistence.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This is consistent with the node's role as a bare compute resource — it provides raw capacity without pre-assigned workloads.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot infrastructure. The typical flow:

1. **PXE boot** — the node's NIC requests an IP via DHCP and downloads a bootloader.
2. **Initramfs / NFS root** — a minimal Alpine image is loaded into RAM, either via TFTP or an NFS-mounted root filesystem.
3. **Registration** — once booted, the node would register itself in the cluster inventory, flipping `registered` to `true`.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and merges it with live telemetry. For `worker-01`, the default metadata assigns `role_badge: "WORKER"` and `purpose: "Cluster node."` with an empty `expected_services` list. The telemetry collector reads `inventory.json` and `profile_infra.yaml` to build a topology map — but since `worker-01` is unreachable, it will appear in the topology with no live telemetry data.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) needs resolution. Possible causes:

- **Node not yet provisioned** — hardware exists in inventory but hasn't been racked/powered on.
- **Network issue** — the node is running but unreachable due to DHCP, DNS, or routing problems.
- **Decommissioned** — the node was removed but the inventory entry wasn't cleaned up.

To resolve: verify physical power and network connectivity, confirm DHCP lease assignment, and check that the PXE boot server is serving the correct Alpine image. Once the node is reachable, discovery should detect the `diskless-alpine-worker` role and clear the drift flag.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the deployment will require:

- A SeaweedFS volume server binary or container in the boot image.
- Configuration for volume data directory (ephemeral or remote-backed).
- A service unit (systemd or OpenRC) to manage the SeaweedFS process.
- Port exposure for the volume server (default: 8080 for volume, 9333 for master).

This would be added to `services.defined` in `profile_infra.yaml` with the appropriate `name`, `port`, `unit`, and `state` fields.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local storage device. Used here for diskless provisioning. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were locally attached. Often used as a root filesystem for diskless nodes. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard. SeaweedFS provides an S3-compatible interface. |
| **DHCP** | Dynamic Host Configuration Protocol — the network protocol that assigns IP addresses to devices automatically when they join a network. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used during PXE boot to download bootloaders and kernel images. |
| **Drift** | The mismatch between `defined` (operator-authored intent) and `detected` (machine-observed reality) states. Drift signals that a node isn't running as expected. |
| **Initramfs** | Initial RAM filesystem — a temporary root filesystem loaded into memory during boot, used to mount the real root filesystem or run entirely in RAM for diskless setups. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd. Man

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:40 PM EST.*
