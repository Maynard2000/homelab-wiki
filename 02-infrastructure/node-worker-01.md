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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly into the node definition.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has been declared in the IaC profile but has not yet completed the registration handshake with the cluster's discovery or telemetry layer. Compare this with `maynard-Z170N-Gaming-5` and `orin-nano`, which are both `registered: true` and actively reporting.

### Role Definitions

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a SeaweedFS volume server that would add distributed, S3-compatible object storage to the cluster.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This contrasts with nodes like `agx-orin` (running `qdrant`, `raphael-rag`, `llama-server`) or `maynard-Z170N-Gaming-5` (running `llama-server` with `qwen2.5-coder-7b`).

---

## Deployment & Wiring

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` to any node without explicit metadata. The `build_topology_json()` function reads `inventory.json`, merges metadata from `_merged_meta()`, and optionally collects live telemetry. Since `worker-01` is `registered: false` and `detected: unreachable`, it will appear in the topology with no live telemetry data — only its declared intent from `profile_infra.yaml`.

The telemetry script also reconciles `expected_services` by iterating over `services.defined` entries, extracting unit names or service names, and appending them to the expected list. For `worker-01`, this loop produces an empty list since no services are defined.

### Drift & Reconciliation

Drift is flagged as `present` because the defined state (`active`) does not match the detected state (`unreachable`). The `state_semantics` block defines:

- **defined**: Operator-authored intent; authoritative.
- **detected**: Machine-observed reality; read-only, refreshed by discovery.

To resolve drift, the node must become reachable on the network and complete its registration. Once discovery can SSH into the node (using the credentials and port from `inventory.json`), it will probe for roles and services, updating the `detected` fields. If the node is running Alpine with the `diskless-alpine-worker` role, discovery should confirm alignment and clear the drift flag.

### Bringing the Node Online

Based on the cluster's Service Bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`), the general steps to activate `worker-01` would be:

1. **Network boot** — Ensure PXE/DHCP infrastructure serves the Alpine diskless image to the node's MAC address.
2. **Inventory entry** — Confirm `inventory.json` contains the correct IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker version for `worker-01`.
3. **Registration** — Set `registered: true` in `profile_infra.yaml` once the node is reachable and verified.
4. **Discovery run** — Trigger the telemetry/discovery pipeline to populate `detected` fields.
5. **Drift check** — Verify `drift: none` after discovery completes.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container.
- A systemd unit (e.g., `seaweedfs-volume.service`) with a defined port.
- Network connectivity to other cluster nodes for replication.
- An entry in `services.defined` with name, port, unit, and state.

This would transform `worker-01` from a bare compute resource into a storage node contributing to the cluster's distributed object store.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **IaC** | Infrastructure as Code — managing server configurations through declarative files (like YAML) rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.lab.local`). |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **Drift** | A mismatch between declared intent (`defined`) and observed reality (`detected`). Indicates config changes or outages. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage with horizontal scalability. |
| **RAM disk** | A portion of RAM used as if it were a disk drive — data is lost on reboot, ideal for stateless/diskless nodes. |
| **Telemetry** | Automated collection of runtime data (status, services, models) from nodes for monitoring and topology mapping. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:08 AM EST.*
