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
| Status (detected) | active |
| Drift | none |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | diskless-alpine-worker |

Defined and detected states are in full alignment — no drift.

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments.

| Property | Source |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field resolves to an Alpine Linux netboot image. The init system and Docker availability are declared in inventory but not yet exercised — no services are defined or detected.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All endpoint values are inventory-templated, consistent with the homelab convention of keeping `profile_infra.yaml` environment-agnostic.

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Services

The services block is empty across all three states:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

No systemd units, no Docker containers, no listening ports. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will collect this node's data and assign it the default role badge `WORKER` with `expected_services: []` unless overridden in the metadata layer.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux kernel and initramfs into RAM. The provisioning flow:

1. **DHCP/PXE** — the node requests an IP and receives a boot image URL.
2. **Kernel + initramfs load** — Alpine's minimal netboot image loads entirely into RAM.
3. **Registration** — the node appears in `inventory.json` and is picked up by `profile_infra.yaml` on the next render cycle.

No systemd services or playbooks are currently wired to this node. When the `seaweedfs-volume` role is activated, expect:

- A new service entry in `profile_infra.yaml` under `worker-01.services.defined` with a SeaweedFS volume unit and port.
- Corresponding systemd unit files deployed via the homelab-iac playbooks.
- Telemetry updates in `lab-runner` to track the new service's health.

### Drift Monitoring

The telemetry system compares `defined` vs. `detected` states. For `worker-01`, both are `active` with `drift: none`. The `loaded_models` list is empty, confirming no inference workloads are running on this node.

### Integration with Cluster Topology

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json`, merges metadata (including role badges and expected services), and produces a topology snapshot. `worker-01` appears as a `WORKER`-badge node with zero expected services — a clean slate ready for workload assignment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. The node downloads its OS image over the network. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. SeaweedFS provides an S3-compatible layer for self-hosted object storage. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lan`), including both hostname and domain suffix. |
| **Drift** | The difference between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Zero drift means perfect alignment. |
| **Init** | The first process started at boot (PID 1). Common init systems include systemd, OpenRC (used by Alpine), and SysVinit. |
| **RAM disk** | A block device residing in volatile memory. A diskless node runs its entire OS from RAM — fast, but stateless. |
| **SeaweedFS** | An open-source distributed file system optimized for small files, providing S3-compatible object storage. Planned as a future role for this node. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files (like `profile_infra.yaml`) rather than manual configuration. |
| **Telemetry** | Automated collection of metrics and state data from cluster nodes, used for monitoring, drift detection, and topology mapping. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:41 PM EST.*
