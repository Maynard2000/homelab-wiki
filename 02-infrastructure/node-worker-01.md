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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly in the manifest.

| Spec | Source Template |
|---|---|
| Model / Hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` are compared.

### Services

No services are defined, detected, or planned in the current manifest. The node is intentionally bare — a clean slate for workload assignment.

---

## Deployment & Wiring

### Registration Status

`worker-01` is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and telemetry pipeline. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reporting.

### Telemetry & Discovery

The telemetry collector (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` to any node entry lacking explicit metadata. Since `worker-01` is unreachable, no live telemetry is collected. The `build_topology_json()` function reads `inventory.json` and merges metadata from the telemetry pipeline — until the node comes online, it will appear in topology with stale or default values.

### Bringing the Node Online

To resolve the current drift and bring `worker-01` into alignment:

1. **Network boot** — Ensure PXE/DHCP infrastructure can serve the Alpine diskless image to the node's MAC address.
2. **Inventory entry** — Populate `~/homelab-iac/inventory.json` with the node's actual IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
3. **Registration** — Set `registered: true` in `profile_infra.yaml` once the node is reachable and verified.
4. **Service assignment** — If workloads are needed, add service entries under `services.defined` with `name`, `port`, `unit`, and `state` fields, following the pattern used by other nodes (e.g., `llama-server` on port `8080`).

### Drift Resolution

Drift is currently `present` because `defined: active` but `detected: unreachable`. Once the node boots and becomes reachable, the discovery pipeline should update `detected` status to `active`, clearing drift. If the node is decommissioned instead, update `defined` to `inactive` to match reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) identifying a host on the network. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage systems like SeaweedFS. |
| **Drift** | A mismatch between the operator's defined intent (`defined`) and the machine's observed reality (`detected`). Indicates config divergence or connectivity loss. |
| **State Semantics** | The three-state model used in `profile_infra.yaml`: `defined` (authoritative intent), `detected` (read-only observed truth), and `future` (planned work, excluded from drift). |
| **Diskless** | A node that boots and runs entirely from RAM with no persistent local storage; state is lost on reboot. |
| **SeaweedFS** | An open-source distributed file system providing S3-compatible object storage with horizontal scalability. |
| **Telemetry** | Automated collection of runtime metrics and status data from cluster nodes, used by `telemetry_payload.py` to build topology maps. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files (here, `profile_infra.yaml` and `inventory.json`). |
| **Init** | The initialization system (e.g., OpenRC, systemd) that starts and manages processes at boot. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:00 PM EST.*
