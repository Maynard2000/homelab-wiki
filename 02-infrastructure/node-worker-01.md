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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been formally onboarded into the cluster's discovery and telemetry pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which carry `registered: true`.

### Roles

| Phase | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (observed) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Services

No services are defined, detected, or planned at this time. The telemetry collector (`lab-runner/telemetry_payload.py`) will automatically merge any services added to the `defined` block into the node's `expected_services` list during topology builds, so adding a service to the YAML is sufficient — no separate service registry update is needed.

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM. The init system and Docker availability are templated from inventory, suggesting the boot image is customized per-node. Because the node runs stateless, any persistent data must be mounted remotely (NFS, iSCSI, or — once the `seaweedfs-volume` role activates — SeaweedFS FUSE mounts).

### Bringing the Node Online

Since the node is currently `unreachable` and `registered: false`, the following steps are needed:

1. **Register in inventory** — Add `worker-01` to `~/homelab-iac/inventory.json` with its IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker version.
2. **Set `registered: true`** — Flip the flag in `profile_infra.yaml` once the node is reachable and discoverable.
3. **Verify discovery** — Run the telemetry collector (`telemetry_payload.py`) with `live=True` to confirm the node appears in the topology JSON and that detected roles populate.
4. **Resolve drift** — Once the node is reachable and running its expected role, `status.detected` should shift from `unreachable` to `active`, and `drift` should clear to `none`.

### Ports & systemd

No ports or systemd units are currently defined for this node. When services are added (e.g., a SeaweedFS volume server), they will follow the same pattern as other cluster nodes: a `name`, `port`, `unit` (systemd service file), and `state` (`enabled` or `on-demand`) entry in the `services.defined` block.

### Playbooks & Automation

The node's configuration is managed through the `homelab-iac` repository. Any Ansible playbooks or provisioning scripts that target `worker-01` will reference it by hostname and resolve its endpoint details from the inventory. The diskless nature means provisioning playbooks should focus on PXE boot configuration and initramfs customization rather than disk partitioning or persistent package installation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `worker-01.home.lan`), as opposed to just the hostname. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution on a machine over a network. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard. "S3-compatible" means a system speaks the same API. |
| **NFS** | Network File System — a protocol that lets a machine mount a remote directory as if it were a local disk. |
| **iSCSI** | Internet Small Computer System Interface — a protocol that block-level storage is accessed over a network, appearing as a local disk to the OS. |
| **FUSE** | Filesystem in Userspace — a framework that lets non-privileged programs create their own filesystems without kernel modules. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (observed) state of a node. Drift means reality doesn't match the plan. |
| **RAM disk** | A portion of RAM used as if it were a block device. Diskless nodes run entirely from RAM, so all state is lost on reboot. |
| **Init system** | The first process (PID 1) that starts on boot and manages all other services — e.g., `systemd`, `OpenRC` (used by Alpine). |
| **SeaweedFS** | An open-source, horizontally-scalable distributed object store that provides an S3-compatible API. Planned as a future role for this node. |
| **Telemetry payload** | A JSON structure built by `telemetry_payload.py` that captures node metadata, services, and topology for monitoring and drift detection. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:40 AM EST.*
