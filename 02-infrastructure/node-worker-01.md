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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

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

### Role Definitions

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned at this time. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This is consistent with the node's diskless, bare-compute role — it is a blank slate awaiting workload assignment.

### Telemetry & Discovery

The node is **not registered** (`registered: false`), meaning it has not been onboarded into the active telemetry pipeline. The `lab-runner/telemetry_payload.py` script collects telemetry from registered nodes and builds a topology JSON. Because `worker-01` is unregistered, it will not appear in live topology reports until registration is completed.

The telemetry script's `_merged_meta()` function assigns a default role badge of `WORKER` and purpose of `"Cluster node."` for any node without explicit metadata — this aligns with `worker-01`'s intended role.

---

## Deployment & Wiring

### Registration

The node is currently unregistered. To bring it online:

1. **Set `registered: true`** in `profile_infra.yaml` once the node is reachable.
2. **Populate `inventory.json`** with the node's actual IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
3. **Ensure network boot** is configured (PXE/DHCP) so the Alpine Linux image loads into RAM on power-on.

### Drift Resolution

Drift is currently `present` because the defined status is `active` but the detected status is `unreachable`. Per the state semantics:

- **Defined** = operator-authored intent (authoritative).
- **Detected** = machine-observed reality (read-only, refreshed by discovery).

To resolve drift, the node must become reachable by the discovery mechanism. Once it responds, the detected status should flip to `active`, and drift should clear to `none`.

### Planned Service Wiring (seaweedfs-volume)

When the `seaweedfs-volume` future role is activated, the node will need:

- A SeaweedFS volume server process (systemd unit or container).
- Network exposure for S3-compatible API traffic.
- Integration with the cluster's distributed storage topology.

No ports or units are defined yet — this is purely aspirational in the current manifest.

### Comparison with Cluster Peers

| Node | Role | Services | Drift |
|---|---|---|---|
| `agx-orin` | edge-ai-worker | qdrant, raphael-rag, llama-server | present |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | llama-server | none |
| `worker-01` | diskless-alpine-worker | *(none)* | present |

`worker-01` is the only node with zero services and a diskless architecture. It fills a different niche from the GPU-accelerated inference nodes — it is a lightweight, ephemeral compute resource.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from the network instead of a local disk. Essential for diskless nodes like `worker-01`. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. SeaweedFS provides an S3-compatible layer. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.homelab.local`) that uniquely identifies a node on the network. |
| **Drift** | The mismatch between *defined* state (what the operator wants) and *detected* state (what the machine actually shows). Drift signals misconfiguration or downtime. |
| **RAM disk** | A portion of RAM treated as block storage. Diskless nodes run entirely from RAM, losing all data on reboot. |
| **SeaweedFS** | An open-source distributed file system with an S3-compatible API, designed for storing large amounts of small files at scale. |
| **Telemetry** | Automated collection of metrics and status data from nodes, used here to build topology maps and detect drift. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative config files (like `profile_infra.yaml`) rather than manual setup. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **Bare compute** | A node with no pre-installed services — a blank slate ready for workload assignment. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:29 AM EST.*
