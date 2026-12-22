# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine intended to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data-migration concerns.

The node currently runs **no defined services** (`services.defined: []`, `services.detected: []`). It is a bare compute resource, ready to accept workloads as the cluster's needs evolve. Its `future` role of `seaweedfs-volume` indicates a planned expansion into distributed object storage, which would give the cluster a horizontally-scalable S3-compatible layer.

### Current Status

| Field | Value |
|---|---|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | diskless-alpine-worker |

Defined and detected states are fully aligned — **no drift is present**. The node is reachable by discovery, and its runtime role matches the operator-authored intent. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's bare state.

---

## Configuration & Components

### Hardware

Hardware specs are parameterized through inventory variables, keeping the profile DRY and portable:

| Property | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved at boot time from the inventory file (`~/homelab-iac/inventory.json`). The `profile_infra.yaml` schema references these variables rather than hardcoding values, so a physical swap of the node requires only an inventory update — no profile edit.

### Endpoint

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three are templated from inventory, meaning the node's network identity is managed centrally. This is critical for a diskless node: if the node's IP changes (e.g., DHCP lease renewal), updating `inventory.json` propagates the change across the entire IaC stack without touching individual node profiles.

### Services

The services arrays are empty across all three states:

- **Defined:** `[]` — no services are declared in the operator's intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no services are planned yet beyond the `seaweedfs-volume` role.

This contrasts sharply with nodes like `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server` with `qwen2.5-coder-7b`). Worker-01 is intentionally blank — a clean slate awaiting workload assignment.

### Role Trajectory

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role of `seaweedfs-volume` signals a planned transition. When activated, worker-01 would host SeaweedFS volume server processes, contributing distributed object storage capacity to the cluster. This would require:

- A [SeaweedFS](/glossary#seaweedfs) volume server binary available in the [RAM](/glossary#ram) disk image.
- Network-accessible storage targets or replication peers.
- A [systemd](/glossary#systemd) unit (or equivalent init service) to manage the volume server lifecycle.
- Port declarations added to the `services.defined` array.

Per the `state_semantics` in `profile_infra.yaml`, future roles are **excluded from drift calculations**, so the current `drift: none` status remains valid even with the planned seaweedfs expansion pending.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, worker-01's deployment pipeline differs from persistent-storage nodes:

1. **PXE/TFTP boot** — the node's firmware requests an address and boot image over the network. The [Alpine Linux](/glossary#alpine-linux) netboot image is served to the node.
2. **Initramfs into RAM** — the kernel and initial filesystem load entirely into memory. No local disk is written.
3. **Service discovery** — once booted, the homelab discovery pipeline detects the node and populates the `detected` state in telemetry. The `lab-runner/telemetry_payload.py` script collects this data and merges it with inventory metadata.

### Telemetry Integration

The telemetry pipeline processes worker-01 through the standard flow:

- `collect_telemetry()` gathers live node state.
- `_merged_meta()` combines inventory data with operator-authored metadata from `profile_infra.yaml`.
- Since worker-01 has no explicit `expected_services`, the telemetry script's default logic applies: `default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})`.
- The `build_topology_json()` function includes worker-01 in the cluster topology map, reading from `inventory.json` and threshold configurations.

### Ports & Firewall

No ports are currently declared or open. When the `seaweedfs-volume` role is activated, the following will need to be configured:

- **SeaweedFS volume server port** (default `8080`) — add to `services.defined` with unit name and state.
- **SSH access** — already parameterized via `${INVENTORY.worker-01.ssh_port}`.
- Any firewall rules on adjacent nodes to permit traffic to the new volume server endpoints.

### Systemd & Init

The `init` field is templated (`${INVENTORY.worker-01.init}`), indicating the init system is resolved from inventory. For Alpine Linux, this is typically **OpenRC**, though the node could be configured with systemd if the RAM disk image includes it. When services are eventually defined, they will follow the homelab convention of declaring `unit` names (e.g., `seaweedfs-volume.service`) and `state` values (`enabled`) in the profile, matching the pattern used on `agx-orin` and `maynard-Z170N-Gaming-5`.

### Drift Monitoring

Worker-01's drift status is `none`, meaning the discovery pipeline confirms the node's runtime state matches the operator's declared intent. This is the expected steady state for a node with no services — there is nothing to drift *from* or *to*. Once services are added, the drift detection will compare `services.defined` against `services.detected` and flag any mismatches.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **RAM disk** | A portion of system memory (RAM) treated as if it were a block storage device. Data is lost on reboot, making it ideal for stateless/diskless nodes. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:30 PM EST.*
