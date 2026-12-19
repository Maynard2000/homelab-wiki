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

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Compare this with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which are `registered: true` and actively reporting.

### Services

No services are defined, detected, or planned at this time. The `services` block is empty across all three states (`defined`, `detected`, `future`). When services are added, they will follow the same pattern used on other nodes — a `name`, `port`, `unit` (systemd unit file), and `state` (enabled/disabled) — as seen on `agx-orin` with its `qdrant`, `raphael-rag`, and `llama-server` services.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless node, `worker-01` relies on network boot infrastructure. The typical flow:

1. **PXE boot** — the node's NIC requests an IP via DHCP, downloads a bootloader via TFTP.
2. **Initramfs load** — Alpine's netboot image is fetched over HTTP/NFS.
3. **Root filesystem** — mounted as a tmpfs (RAM disk) or via NFS/iSCSI from a storage node.
4. **Configuration injection** — cloud-init or a custom script pulls node-specific config from the IaC repo.

Because the node runs in RAM, any state not written to remote storage is lost on reboot. This is by design — the `diskless-alpine-worker` role assumes workloads are either stateless or write to external volumes.

### Planned Role: seaweedfs-volume

The `future` role `seaweedfs-volume` suggests this node will eventually run a **SeaweedFS volume server**, providing distributed, S3-compatible object storage. When activated, this would require:

- A `seaweedfs` systemd unit (following the `unit: seaweedfs.service` convention).
- A designated port (SeaweedFS volume servers typically use `8080`).
- Network-reachable storage from other cluster nodes.
- Persistent configuration (likely via NFS mount or config server, since local disk is absent).

### Telemetry & Discovery

The `lab-runner/telemetry_payload.py` script collects node telemetry and builds a topology JSON. For `worker-01`, the telemetry collector would report:

- **Role badge**: `WORKER` (default from the telemetry script).
- **Expected services**: empty list, since `services.defined` is `[]`.
- **Reachability**: currently `unreachable`, meaning the node is either powered off, not yet network-booted, or firewalled from the discovery endpoint.

### Drift Resolution

Drift is present because `defined: active` but `detected: unreachable`. To resolve:

1. **Power on / PXE boot** the node and confirm it reaches the network.
2. **Verify SSH** connectivity on the configured `${INVENTORY.worker-01.ssh_port}`.
3. **Run discovery** to update the `detected` state in `profile_infra.yaml`.
4. **Set `registered: true`** once the node is fully onboarded.

### Systemd & Playbooks

No systemd units or Ansible playbooks are currently associated with `worker-01`. When the node is brought online, deployment will likely follow the **Service Bringup SOP** (`homelab-iac/docs/runbooks/service-bringup-sop.md`), which standardizes how new services are declared, enabled, and verified across the cluster.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads its OS image over the network during startup. |
| **TFTP** | Trivial File Transfer Protocol — a simple, lightweight file-transfer protocol often used during PXE boot to deliver bootloaders. |
| **DHCP** | Dynamic Host Configuration Protocol — the network service that automatically assigns IP addresses to devices joining a network. |
| **NFS** | Network File System — a protocol that lets a machine mount a directory from a remote server as if it were a local disk. |
| **iSCSI** | Internet Small Computer Systems Interface — a protocol that delivers block-level storage over a network, making remote disks appear as local ones. |
| **tmpfs** | Temporary File System — a RAM-backed filesystem. Data stored here is fast but lost on reboot. |
| **S3** | Simple Storage Service (Amazon) — the de facto standard API for object storage. "S3-compatible" means a system speaks the same API as AWS S3. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system that provides S3-compatible object storage and a POSIX-like file system. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning IT infrastructure using machine-readable definition files (like YAML or JSON) rather than manual processes. |
| **Drift** | A mismatch between the *defined* (intended) state of a system and its *detected* (actual observed) state. Drift signals that something has changed or is misconfigured. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:34 PM EST.*
