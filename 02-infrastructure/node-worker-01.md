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

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The `registered: false` flag means the node has not yet completed its first successful registration handshake with the cluster's discovery layer. This is consistent with the `unreachable` detected status — the node is declared in IaC but has not been observed live.

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a SeaweedFS volume server that would add distributed, S3-compatible object storage to the cluster.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This is expected for a diskless worker: services are typically injected at boot time via initramfs scripts or remote orchestration rather than baked into the profile.

---

## Deployment & Wiring

### Network Boot & Registration

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to pull its Alpine Linux image into RAM. The boot process typically involves:

1. **DHCP + TFTP** — the node receives an IP and downloads a bootloader.
2. **PXE image load** — a minimal Alpine netboot image is loaded into RAM.
3. **Initramfs scripts** — custom scripts mount remote storage (NFS, iSCSI, or SeaweedFS FUSE once that role is active) and start any workload containers or processes.

Because `registered: false`, the node has not yet completed step 3's registration callback to the cluster inventory. Until this handshake succeeds, the node will remain in `unreachable` state and drift will persist.

### Drift Resolution

To clear drift, the node must:

1. **Become reachable** — confirm network connectivity and that the discovery agent (or telemetry collector) can reach the node's `${INVENTORY.worker-01.ip}:${INVENTORY.worker-01.ssh_port}`.
2. **Report its role** — the detected roles array should populate with `diskless-alpine-worker` once the node identifies itself.
3. **Report services** — if any services are started at boot, they should appear in `services.detected`.

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and merges it with inventory. The `_merged_meta()` function reads `expected_services` from the node entry and appends any units found in `services.defined` that aren't already listed. Since `worker-01` has no defined services, this merge is a no-op — but the mechanism is in place for when services are added.

### Playbook & IaC Integration

The node is declared in `~/homelab-iac/profile_infra.yaml` under the `nodes` key. Any Ansible playbooks or automation targeting `worker-01` should reference it by hostname and use the templated inventory variables rather than hardcoded values. The `iac_repo` path (`~/homelab-iac`) is the single source of truth for all node declarations.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will run a SeaweedFS volume server process. This would:

- Add a new entry to `services.defined` with the volume server's port and systemd unit.
- Require persistent (or semi-persistent) storage for volume data — a tension with the diskless architecture that will need resolution (e.g., RAM-backed volumes with replication, or a small local SSD for volume chunks).
- Expose an S3-compatible API endpoint for object storage operations across the cluster.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a computer to boot from a network interface rather than local storage. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network automatically. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used during network boot to download bootloaders and images. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.homelab.local`). |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (observed) state of a node. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a de facto standard for S3-compatible storage systems. |
| **Initramfs** | Initial RAM filesystem — a temporary root filesystem loaded into memory during boot, used to prepare the real root filesystem or run early-stage scripts. |
| **SeaweedFS** | An open-source distributed storage system designed for storing large amounts of small files, with S3-compatible API support. |
| **Diskless** | A node that has no local boot disk; it boots entirely from the network and runs in RAM. |
| **Telemetry**

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:41 PM EST.*
