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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — no hardcoded IPs, RAM sizes, or OS versions in the profile itself.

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

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (observed) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` drives the drift flag.

### Services

No services are defined, detected, or planned for this node at present. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically merge any services added to `profile_infra.yaml` into the expected-services list for topology reporting.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry systems. Until registration is complete, the node will appear as `unreachable` in detection scans, which is the expected behavior — not a fault condition.

### Bringing the Node Online

To resolve the current drift and bring `worker-01` into alignment:

1. **Network boot** — Ensure PXE/DHCP is serving the Alpine diskless image to the node's MAC address.
2. **Inventory registration** — Add the node's real hardware specs, IP, and SSH port to `~/homelab-iac/inventory.json` under the `worker-01` key.
3. **Set `registered: true`** in `profile_infra.yaml` once the node is reachable.
4. **Discovery scan** — Run the telemetry collector (`telemetry_payload.py`) with `live=True` to confirm the node reports its role badge and status.

### Telemetry Integration

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json`, merges node metadata (including role badges and expected services), and produces the topology map. Once `worker-01` is reachable, it will appear in the topology output with its `WORKER` role badge and an empty service list.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container
- Network connectivity to the cluster's master/topology servers
- A systemd unit or init script (depending on `${INVENTORY.worker-01.init}`)
- Port definitions added to `services.defined` in `profile_infra.yaml`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host. |
| **SOP** | Standard Operating Procedure — a documented step-by-step process for performing a task consistently. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation made from the initial letters of a phrase. |
| **Drift** | The mismatch between what is *defined* (intended configuration) and what is *detected* (actual observed state). |
| **Diskless** | A node with no local storage for the OS; it boots and runs entirely from RAM over the network. |
| **SeaweedFS** | An open-source distributed object storage system that provides an S3-compatible API with horizontal scalability. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry-standard interface for storing files via HTTP. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files rather than manual setup. |
| **RAM** | Random Access Memory — volatile, fast working memory; data is lost on power-off. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution on a machine. |
| **Init** | Initialization system — the first process started at boot (e.g., systemd, OpenRC) that manages all other services. |
| **Docker** | A platform for running applications in lightweight, isolated containers. |
| **Telemetry** | Automated collection and transmission of data (metrics, status) from remote nodes for monitoring. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:54 AM EST.*
