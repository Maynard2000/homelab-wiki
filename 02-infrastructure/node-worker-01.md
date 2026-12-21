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

Hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at deploy time from `inventory.json`. This is standard practice for diskless nodes whose hardware may change between reboots or PXE sessions.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

The node's network identity is also templated:

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

`worker-01` is marked `registered: false` in `profile_infra.yaml`. This means the node has not yet completed the registration handshake with the cluster's discovery and inventory system. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which are `registered: true`.

### Role Roadmap

| Phase | Role |
|---|---|
| Defined (now) | `diskless-alpine-worker` |
| Detected | *(none — unreachable)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a SeaweedFS volume server that would add distributed, S3-compatible object storage to the cluster.

### Services

No services are defined, detected, or planned in the current YAML. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When the `seaweedfs-volume` role is activated, a corresponding service entry (likely a `seaweedfs` unit on a dedicated port) will be added here.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The Alpine Linux "netboot" variant is purpose-built for this: it downloads a compressed filesystem image over TFTP/HTTP at boot, mounts it as a tmpfs root, and runs entirely in memory. No local disk is required.

Key implications:

- **No persistent state** — all writes are lost on reboot. Any data that must survive requires remote storage (NFS, iSCSI, or the planned SeaweedFS volumes).
- **Fast provisioning** — re-imaging is simply a matter of updating the PXE boot image or kernel command line.
- **Ephemeral IP** — the node's IP is resolved via `${INVENTORY.worker-01.ip}`, suggesting DHCP or a DHCP reservation managed outside the IaC repo.

### Telemetry & Discovery

The `lab-runner/telemetry_payload.py` script collects telemetry from cluster nodes. For `worker-01`, since no explicit metadata is found, the script applies its default:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

This default badge (`WORKER`) is generic and does not reflect the more specific `diskless-alpine-worker` role defined in `profile_infra.yaml`. Once the node becomes reachable and registered, discovery should populate the `detected` roles and services arrays, resolving the current drift.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) indicates the node is either powered off, not yet network-booted, or has a network connectivity issue. To resolve:

1. **Power on / PXE boot** the node and confirm it receives a DHCP lease.
2. **Verify SSH reachability** on the port defined in `${INVENTORY.worker-01.ssh_port}`.
3. **Run discovery** to populate `detected` fields in `profile_infra.yaml`.
4. **Set `registered: true`** once the node completes the registration handshake.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will run a SeaweedFS volume server. This would involve:

- Adding a `seaweedfs` service entry with a dedicated port and systemd unit to `profile_infra.yaml`.
- Configuring the SeaweedFS volume server to use remote or RAM-backed storage (consistent with the diskless architecture).
- Ensuring the node can reach the SeaweedFS master server(s) on the cluster network.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads its OS image via TFTP/HTTP before any OS is loaded. |
| **TFTP** | Trivial File Transfer Protocol — a simple, low-overhead file transfer protocol often used during PXE boot to deliver kernel and initramfs files. |
| **DHCP** | Dynamic Host Configuration Protocol — the network service that automatically assigns IP addresses to devices when they connect. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution on a machine over a network. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning IT infrastructure using machine-readable definition files (like YAML) rather than manual processes. |
| **Drift** | A mismatch between the *defined* (intended) state of a system and its *detected* (actual observed) state. Drift signals that something has changed or is misconfigured. |
| **Diskless** | A

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:25 PM EST.*
