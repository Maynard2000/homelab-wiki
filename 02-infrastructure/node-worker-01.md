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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly into the manifest.

| Spec | Source Template |
|---|---|
| Model / Hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the `init` and `docker` fields are especially significant. A diskless Alpine node typically uses a minimal initramfs-based boot rather than a full systemd tree, and Docker availability depends on whether the initramfs includes container runtime hooks or whether Docker is loaded post-boot via the network.

### Endpoint & Registration

| Field | Value |
|---|---|
| Registered | `false` |
| Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The `registered: false` flag means the node is **not yet enrolled** in the cluster's discovery or orchestration layer. This is consistent with the `detected: unreachable` status — the node exists in the IaC manifest as a planned resource but has not been brought online or connected to the management plane.

### Role Definitions

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The single defined role — `diskless-alpine-worker` — is the operator's authored intent. No roles have been detected at runtime, which aligns with the node being unreachable. The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`, so its absence does not inflate the drift metric.

### Services

The node has **zero defined, detected, or future services**. This is a clean-slate compute node. When services are eventually assigned, they will follow the same pattern used across the cluster: a `name`, `port`, `unit` (systemd unit file), and `state` (enabled/on-demand) declared in `profile_infra.yaml`.

## Deployment & Wiring

### Bringing the Node Online

Since `worker-01` is currently unregistered and unreachable, the path to operational status involves several steps:

1. **Network boot provisioning** — The node must PXE-boot (or equivalent) into its Alpine Linux image. The initramfs should include network configuration pointing to the homelab's DHCP/DNS infrastructure.

2. **Inventory registration** — Once reachable, the node's details (IP, SSH port, FQDN, hardware specs) must be populated in `~/homelab-iac/inventory.json`. The `${INVENTORY.worker-01.*}` templates in `profile_infra.yaml` will then resolve to real values at render time.

3. **Flipping `registered` to `true`** — After inventory is populated, the `registered` field in the node's YAML block should be set to `true`, signaling to discovery tooling (like `telemetry_payload.py`) that this node is in scope for telemetry collection and topology mapping.

4. **Drift resolution** — Once the node is reachable and its roles/services are detected at runtime, the `detected` fields should align with `defined`, and `drift` should transition from `present` to `none`.

### Telemetry Integration

The `telemetry_payload.py` script in the `lab-runner` directory collects node metadata and telemetry. For `worker-01`, the default metadata payload assigns:

- `role_badge`: `"WORKER"`
- `purpose`: `"Cluster node."`
- `expected_services`: `[]` (empty, matching the manifest)

The script's `build_topology_json()` function reads `inventory.json` and merges it with live telemetry (when `live=True`). Until `worker-01` is registered and reachable, it will appear in topology output with no telemetry data or with an unreachable status.

### Planned Future: SeaweedFS Volume

The `future` role `seaweedfs-volume` suggests this node will eventually run a **SeaweedFS volume server**, providing distributed, S3-compatible object storage. When this role is activated, the node will need:

- A `seaweedfs` service entry with a defined port and systemd unit
- Persistent or replicated storage (which may conflict with the diskless architecture — this could mean attaching remote volumes or adding ephemeral disk space)
- Network exposure for S3 API access from other cluster nodes

This future role is excluded from current drift calculations and does not affect the node's present-state assessment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network instead of a local disk. Essential for diskless nodes. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (like `profile_infra.yaml`) rather than manual configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including both the hostname and the domain (e.g., `worker-01.homelab.local`). |
| **Drift** | The divergence between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Drift signals misconfiguration, downtime, or unmanaged changes. |
| **S3** | Simple Storage Service — Amazon's object storage API, which has become a de facto standard. SeaweedFS provides an S3-compatible interface. |
| **SeaweedFS** | An open-source distributed storage system designed for storing large amounts of small files. It provides an S3-compatible API and is often used in homelabs for object storage. |
| **Initramfs** | Initial RAM File System — a temporary root filesystem loaded into memory during boot. For diskless nodes, the initramfs *is* the operating environment. |
| **RAM** | Random Access Memory — volatile memory. Disk

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:40 PM EST.*
