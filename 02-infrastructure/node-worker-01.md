# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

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

| Property | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

The node is **not yet registered** (`registered: false`), which means it has not completed the onboarding handshake with the cluster's discovery and telemetry pipeline.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role of `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current expectation.

### Services

No services are defined, detected, or planned in the current manifest. The node is intentionally blank — a clean slate for workload assignment.

---

## Deployment & Wiring

### Registration & Discovery

Because `registered: false`, `worker-01` has not been onboarded into the cluster's active discovery loop. The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and expected services from `inventory.json` and `profile_infra.yaml`. Until registration is complete, the node will appear as `unreachable` in detection scans, which is the expected state for an un-onboarded diskless node.

To bring the node online:

1. **Set `registered: true`** in `profile_infra.yaml` once the node is physically racked and network-connected.
2. **Populate `inventory.json`** with the node's real IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
3. **Ensure PXE boot** is configured on the network so the node can pull its Alpine Linux image and boot into RAM.
4. **Verify reachability** — after boot, the discovery scanner should detect the node and transition `status.detected` from `unreachable` to `active`, clearing drift.

### Drift Resolution

Drift is currently `present` because `status.defined` is `active` but `status.detected` is `unreachable`. This is expected for an unregistered node. Once the node boots and becomes reachable, the detection cycle should reconcile the two states. If drift persists after the node is online, check:

- Network connectivity (VLAN, switch port, DHCP/PXE relay)
- SSH key deployment for discovery access
- Firewall rules blocking the discovery scanner

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container
- Network-accessible volume storage (or a RAM-backed volume for ephemeral use)
- A systemd unit or init script to manage the volume server process
- Port configuration added to `services.defined` in `profile_infra.yaml`

This would transform `worker-01` from a blank compute node into a distributed storage contributor, complementing the cluster's existing services on `agx-orin` (Qdrant, Raphael-RAG, llama-server) and `maynard-Z170N-Gaming-5` (llama-server).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from the network instead of a local disk. The node downloads its OS image over the network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name that uniquely identifies a node on the network (e.g., `worker-01.homelab.local`). |
| **Drift** | The mismatch between what the operator *intends* (`defined`) and what the machine *actually shows* (`detected`). Drift signals a configuration gap. |
| **Diskless** | A node with no local storage for the OS. It boots into RAM over the network and discards all state on reboot. |
| **SeaweedFS** | An open-source distributed object storage system that provides an S3-compatible API. A `seaweedfs-volume` node stores data chunks across the cluster. |
| **S3** | Simple Storage Service — Amazon's object storage API, now a de facto standard for distributed storage interfaces. |
| **RAM** | Random Access Memory — volatile memory. A diskless node runs entirely in RAM; all data is lost on power-off. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Manages service lifecycle (start, stop, enable, disable). |
| **VLAN** | Virtual Local Area Network — a logical network segment that can span multiple physical switches, used to isolate or group traffic. |
| **DHCP** | Dynamic Host Configuration Protocol — the network protocol that automatically assigns IP addresses to devices joining a network. |
| **Telemetry** | Automated collection of metrics and status data from nodes, used for monitoring, drift detection, and topology mapping. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:45 PM EST.*
