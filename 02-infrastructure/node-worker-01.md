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

Hardware specs are templated from the inventory file (`inventory.json`) via variable interpolation in `profile_infra.yaml`:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

All values resolve at profile-render time. The node's hardware profile is not hardcoded — it is pulled from the central inventory, keeping `profile_infra.yaml` portable across different physical machines.

### Endpoint

| Field | Source |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is registered (`registered: true`) and reachable via SSH on its designated port.

### Services

The services arrays are empty across all three states:

- **Defined:** `[]` — no operator-intended services.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no planned service additions yet.

This is intentional. `worker-01` is a raw compute slot. The telemetry pipeline's `build_topology_json()` function will collect its status alongside other nodes, but with no `expected_services` to validate, the node contributes only uptime and reachability data to the topology map.

### Role Roadmap

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this role would transform `worker-01` from a passive compute node into an active participant in the cluster's distributed storage layer.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs. The root filesystem is mounted as a RAM disk (tmpfs or similar). No persistent disk is required or expected.

### Telemetry Integration

The node is picked up by `lab-runner/telemetry_payload.py` through the standard discovery flow:

1. `build_topology_json()` reads `inventory.json` for the node list.
2. `_merged_meta()` applies default metadata — role badge `WORKER`, purpose `"Cluster node."` — since no explicit metadata overrides exist for this node.
3. The `expected_services` list is built from `services.defined` entries; since the array is empty, no service-level health checks are generated.

### Drift Monitoring

The `state_semantics` block defines drift as the delta between `defined` (operator intent) and `detected` (observed reality). For `worker-01`, both are `active` with matching roles, so drift is `none`. The `future` state (`active`) is tracked but excluded from drift math.

### No Systemd Units or Playbooks

Because no services are defined, there are no systemd units, Ansible playbooks, or port mappings to document for this node. When the `seaweedfs-volume` role is activated, the deployment section will be expanded with:

- [SeaweedFS](/glossary#seaweedfs) volume server unit file
- Port assignments (Filer, Volume, S3 gateway)
- [Ansible](/glossary#ansible) playbook for volume provisioning
- Storage backend configuration

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol for booting a computer over the network without a local OS or disk. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object stores. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `worker-01.lab.local`). |
| **tmpfs** | Temporary File System — a RAM-backed filesystem; data is lost on reboot. Ideal for diskless nodes. |
| **Drift** | The difference between operator-defined intent (`defined`) and machine-observed reality (`detected`). Zero drift means the node matches its spec. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage with horizontally scalable volumes. |
| **Telemetry** | Automated collection of metrics and status data from nodes, used here to build a live topology map. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable config files rather than manual setup. |
| **Init** | The initialization system (e.g., systemd, OpenRC) that starts and manages processes at boot. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:47 AM EST.*
