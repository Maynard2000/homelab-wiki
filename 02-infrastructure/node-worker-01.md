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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly into the manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current obligation.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically populate `expected_services` from any entries added to `services.defined` in the profile, so adding a service to the YAML is sufficient to begin monitoring it.

---

## Deployment & Wiring

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been onboarded into the active discovery and management loop. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which are `registered: true` and reachable.

### Bringing the Node Online

To resolve the current drift (`defined: active` vs. `detected: unreachable`), the following steps apply:

1. **Network boot** — Ensure PXE/DHCP infrastructure is serving the Alpine diskless image to the node's MAC address. The node must obtain an IP matching `${INVENTORY.worker-01.ip}`.
2. **SSH reachability** — Verify that `ssh_port` is open and the host key is accepted by the discovery agent.
3. **Set `registered: true`** — Once the node is reachable and healthy, flip the registration flag in `profile_infra.yaml` so the telemetry collector includes it in live topology builds.
4. **Role assignment** — If the node is intended to run `seaweedfs-volume` workloads, promote that role from `future` to `defined` and add the corresponding service entries (port, unit name, state).

### Telemetry Integration

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json`, iterates all nodes, and merges metadata from the profile. Once `worker-01` is reachable, its telemetry will appear in the topology output automatically — no additional wiring is needed beyond registration and network connectivity.

### Drift Resolution Checklist

| Step | Action | Owner |
|---|---|---|
| 1 | Confirm PXE boot serves correct image | Network admin |
| 2 | Verify SSH access on declared port | Operator |
| 3 | Flip `registered: true` in profile | Operator |
| 4 | Confirm discovery detects node | Automated |
| 5 | Drift clears to `none` | Automated |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage systems. |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what discovery actually observes (`detected`). |
| **RAM disk** | A portion of volatile memory used as if it were a block device; data is lost on power-off. |
| **Stateless** | A system that stores no persistent data locally; all state lives elsewhere or is regenerated on each boot. |
| **SeaweedFS** | An open-source distributed object store designed for billions of files with O(1) disk seeks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual configuration. |
| **Telemetry** | Automated collection of metrics and status data from running systems for monitoring and reporting. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from the initial letters of each word (e.g., PXE, RAM, IaC). |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:17 PM EST.*
