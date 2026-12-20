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

Hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at deploy time from the central `inventory.json`. This is standard practice for diskless nodes whose hardware may vary across re-imaging events.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All endpoint values are inventory-templated. The node is **not registered** (`registered: false`), meaning it has not yet completed onboarding into the cluster's service registry or discovery pipeline.

### Role Definitions

| Phase | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (observed) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The gap between defined and detected roles confirms the node is either offline or has not yet been provisioned with the software stack that would announce its role.

### Services

No services are defined, detected, or planned at the service level. The `seaweedfs-volume` future role implies that when the node is brought online, a SeaweedFS volume server will likely be deployed — but no unit name, port, or state has been specified yet in `profile_infra.yaml`.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM. The boot process typically involves:

1. **DHCP** — assigns an IP from the pool and points to the PXE boot server.
2. **TFTP/HTTP** — delivers the Alpine netboot kernel and initramfs.
3. **Initramfs** — mounts a RAM-based root filesystem; no persistent writes.

Because the node is currently `unreachable`, the boot infrastructure (DHCP scope, PXE server, or Alpine mirror) may need verification before the node can join the cluster.

### Telemetry & Discovery

The telemetry pipeline in `lab-runner/telemetry_payload.py` collects node state by reading `inventory.json` and merging metadata. For `worker-01`, the pipeline applies defaults:

- **Role badge:** `WORKER`
- **Purpose:** `"Cluster node."`
- **Expected services:** `[]` (empty, since no services are defined)

The `build_topology_json()` function reads the inventory, collects telemetry (live or cached), and produces a topology map. Since `worker-01` is unreachable, it will appear in the topology with no live telemetry data.

### Drift Resolution

Drift is present because the defined state says `active` but the detected state says `unreachable`. To resolve:

1. **Verify physical/network connectivity** — confirm the node is powered on and connected to the lab network.
2. **Check DHCP/PXE infrastructure** — ensure the boot server is serving the correct Alpine image.
3. **Confirm inventory variables** — validate that `${INVENTORY.worker-01.ip}`, `${INVENTORY.worker-01.ssh_port}`, and related variables resolve correctly in `inventory.json`.
4. **Re-run discovery** — once reachable, the discovery pipeline should detect the node and update `detected` status to `active`, clearing drift.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect a new service entry in `profile_infra.yaml` with:

- A **unit name** (e.g., `seaweedfs-volume.service`)
- A **port** for the volume server (typically 8080 for volume, 9333 for master)
- **State:** `enabled`

This would transform `worker-01` from a bare compute resource into a distributed storage node, complementing the cluster's existing inference and RAG services running on `agx-orin` and `maynard-Z170N-Gaming-5`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a standard that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network before any OS is installed. |
| **DHCP** | Dynamic Host Configuration Protocol — the network service that automatically assigns IP addresses to devices when they connect. Essential for diskless nodes that need an IP before they can boot. |
| **TFTP** | Trivial File Transfer Protocol — a simple, lightweight file transfer protocol often used during PXE boot to deliver the initial boot files. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | The mismatch between what the operator *intends* a system to look like (defined state) and what is *actually observed* (detected state). Drift signals that something has changed or a system is not behaving as expected. |
| **SeaweedFS** | An open-source distributed object storage system designed for handling large amounts of small files. It provides an S3-compatible API and is commonly used in homelab clusters for scalable storage. |
| **S3** | Simple Storage Service — Amazon's object storage API, which has become the de facto standard for S3-compatible storage systems like SeaweedFS and MinIO. |
| **RAM disk** | A portion of RAM used as if it were a disk drive. Diskless nodes run entirely from RAM, meaning all data is lost on reboot. |
| **Init** | The initialization system (e.g., systemd,

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:32 AM EST.*
