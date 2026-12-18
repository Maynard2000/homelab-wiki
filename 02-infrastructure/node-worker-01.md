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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs or hardware details into the declarative manifest.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is also templated:

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none — node unreachable)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current requirement.

### Services

No services are defined, detected, or planned at this time. The node is a clean slate — no systemd units, no Docker containers, no listening ports.

---

## Deployment & Wiring

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been fully onboarded into the cluster's discovery and telemetry pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, which are both `registered: true`.

### Telemetry Integration

The telemetry collector (`lab-runner/telemetry_payload.py`) reads `inventory.json` and builds a topology map. For each node, it merges metadata including `role_badge`, `purpose`, and `expected_services`. Since `worker-01` has an empty `services.defined` list, its `expected_services` array will be empty — the telemetry system will track it but expect no running units.

### Drift Resolution

Drift is currently **present** because the defined state says `active` but the detected state says `unreachable`. To resolve:

1. **Verify network connectivity** — confirm the node has a valid DHCP lease or static IP and can reach the cluster network.
2. **Confirm PXE boot** — ensure the diskless boot image is served and the node can pull its root filesystem.
3. **Re-run discovery** — once reachable, the discovery agent should detect the `diskless-alpine-worker` role and update `detected` fields, clearing drift.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, expect:

- A SeaweedFS volume server process running on the node
- New entries in `services.defined` with a unit name and port
- Persistent (or replicated) storage requirements — reconcile with the diskless design by using RAM-backed volumes or network-attached storage

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing and retrieving objects. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), as opposed to a short hostname. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (observed) state of a node. Drift signals that something has changed or a system is not behaving as declared. |
| **Diskless** | A machine with no local storage for the OS. It boots entirely from network resources and runs in RAM. Rebooting wipes all state. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files. Often used as a lightweight, S3-compatible object store. |
| **Systemd unit** | A service definition file managed by `systemd`, the init system on most modern Linux distributions. Units declare how a service starts, stops, and restarts. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Telemetry** | Automated collection of metrics and status data from systems. In this homelab, telemetry feeds the topology map and drift-detection pipeline. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:04 AM EST.*
