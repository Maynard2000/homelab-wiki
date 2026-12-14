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
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the init system and Docker availability are critical to understand. Alpine Linux typically uses **OpenRC** or **BusyBox init** rather than systemd. If Docker is present, it would run containers from RAM-backed overlay storage — ephemeral by design.

### Endpoint & Network Identity

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`) in the cluster inventory, which explains why discovery cannot reach it. Registration is the prerequisite for the telemetry pipeline (`lab-runner/telemetry_payload.py`) to collect live metrics and report detected roles and services.

### Role Definitions

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none — unreachable)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This contrasts with nodes like `agx-orin` (which runs Qdrant, Raphael-RAG, and llama-server) or `maynard-Z170N-Gaming-5` (which runs llama-server on port 8080).

## Deployment & Wiring

### Registration & Discovery

To bring `worker-01` online, the following steps are required:

1. **Register the node** — set `registered: true` in `profile_infra.yaml` and ensure the node's IP, SSH port, and FQDN are populated in `~/homelab-iac/inventory.json`.
2. **Network boot** — the node must PXE-boot or otherwise network-boot into its Alpine Linux image. The init system and Docker runtime are templated from inventory, so the boot image must match.
3. **SSH reachability** — the telemetry collector (`telemetry_payload.py`) uses SSH to probe nodes. The `ssh_port` from inventory must be open and the node must accept key-based auth.

### Telemetry Integration

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json`, merges metadata from `_merged_meta()`, and collects live telemetry when `live=True`. For `worker-01`, the default metadata assigns `role_badge: "WORKER"` and `purpose: "Cluster node."` with an empty `expected_services` list. Once services are defined in the profile, the telemetry pipeline will automatically pick them up by iterating over `services.defined` entries and extracting unit names.

### Drift Resolution

Current drift is **present** because the defined status is `active` but the detected status is `unreachable`. To resolve:

- Confirm the node is powered on and network-booted.
- Verify IP and SSH port in `inventory.json` match the actual boot-time address.
- Run discovery to refresh the `detected` state in the profile.

Once the node is reachable and its role badge is observed at runtime, drift should clear to `none`.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect new entries in `services.defined` with a SeaweedFS volume server unit, a dedicated port, and a systemd (or OpenRC) service definition. The diskless architecture is well-suited for this role — SeaweedFS volumes can be backed by remote or ephemeral storage, and the stateless design means volume servers can be replaced without data loss if replication is configured across multiple workers.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol for booting a computer over the network without a local OS or disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.homelab.local`) that uniquely identifies a node on the network. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote command-line access to a machine. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object storage. |
| **RAM** | Random Access Memory — volatile memory; a diskless node runs entirely from RAM, losing all state on power-off. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd. |
| **Drift** | A mismatch between the operator-defined desired state and the machine-observed detected state. |
| **SeaweedFS** | An open-source distributed object storage system designed for horizontal scaling with S3-compatible API support. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through declarative, machine-readable configuration files. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using three letters (e.g., SSH, RAM, PXE). |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:56 PM EST.*
