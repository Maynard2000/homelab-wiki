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

All hardware specs are templated via `${INVENTORY.worker-01.*}` variables, resolved at deploy time from `inventory.json`. The node's OS is Alpine Linux, chosen for its minimal footprint (~5 MB base image) and musl-based userspace — ideal for diskless, RAM-only operation.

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

### Roles

| Phase | Role(s) |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none — unreachable)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition: worker-01 would host SeaweedFS volume servers, contributing distributed, S3-compatible object storage to the cluster. This is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Services

No services are defined, detected, or planned at this time. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When services are added, they will follow the standard pattern used across the cluster (e.g., `agx-orin`'s `qdrant`, `raphael-rag`, `llama-server`), each specifying a `name`, `port`, `unit`, and `state`.

---

## Deployment & Wiring

### Registration Status

`worker-01` is **not registered** (`registered: false`). This means it has not yet been onboarded into the active discovery and management pipeline. Registration would involve adding the node's endpoint details to `inventory.json` and ensuring the telemetry collector can reach it.

### Drift & Unreachability

The node's `status.detected` is `unreachable` while `status.defined` is `active`, producing a `drift: present` flag. This is expected for a node that is either:

- Not yet powered on or network-connected
- In a provisioning state (diskless boot not yet completed)
- Intentionally offline pending configuration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) will continue to report the node with its default `WORKER` badge until live discovery confirms its state.

### Network Boot & Diskless Operation

As a diskless Alpine node, worker-01 relies on:

1. **PXE boot** — the node's firmware requests an IP and boot image via DHCP/TFTP on the local network.
2. **Initramfs in RAM** — the Alpine netboot image loads into memory; no local disk is required.
3. **Remote root or overlay** — any persistent needs (logs, scratch) are directed to remote storage or tmpfs.

No systemd units, Docker containers, or port mappings are currently configured. Once the node is reachable and services are defined, deployment would follow the cluster's standard pattern:

- **systemd units** for any native services (as seen on `agx-orin` with `qdrant.service`, `raphael-rag.service`, `llama-server.service`)
- **Ansible playbooks** in `homelab-iac` for configuration management
- **`profile_infra.yaml`** updates to declare services, roles, and expected state

### Bringing worker-01 Online

To resolve drift and activate the node:

1. Confirm network connectivity (DHCP lease, PXE availability).
2. Complete diskless boot and verify SSH access.
3. Update `inventory.json` with live hardware specs.
4. Set `registered: true` in `profile_infra.yaml`.
5. Define any services and roles in the node's YAML block.
6. Run discovery to confirm `detected` state aligns with `defined`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine contacts a PXE server via DHCP and TFTP to download a boot image. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing and retrieving objects. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution over a network. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used during PXE boot to deliver boot images. |
| **RAM-only / diskless** | The operating system runs entirely in volatile memory. On power-off, all state is lost — eliminating disk wear and simplifying maintenance. |
| **Drift** | A mismatch between the operator's *defined* intent (what should be true) and the *detected* reality (what is actually observed). Drift signals misconfiguration or downtime. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with an S3-compatible API, designed for storing large amounts of small files. |
| **systemd** | The init system and service manager used by most modern Linux distributions. Services are defined as `.service` unit files. |
| **Ansible playbook** | A declarative YAML script that automates configuration and deployment across multiple machines. |
| **init** | The first process started at boot (PID 1). Determines how services are managed (e.g., systemd, OpenRC on Alpine). |
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot — useful for scratch space on diskless nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:15 AM EST.*
