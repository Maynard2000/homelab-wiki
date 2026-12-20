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

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's current bare state.

---

## Configuration & Components

### Hardware & OS

Hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at deploy time from the central `inventory.json`. This is standard practice for diskless nodes whose hardware may change between re-imaging cycles.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` (Alpine Linux) |
| Init | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Phase | Role(s) |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none — unreachable)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. When activated, worker-01 would host SeaweedFS volume servers, contributing distributed, S3-compatible object storage to the cluster. This role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Services

No services are defined, detected, or planned in the current YAML. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When the `seaweedfs-volume` role is activated, corresponding service entries (e.g., `seaweed-fuse`, `seaweed-volume`) would be added to the `defined` block with associated ports and systemd units.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the active discovery and management pipeline. Registration would involve:

1. Adding the node's endpoint details to `inventory.json`.
2. Ensuring SSH connectivity from the control plane.
3. Confirming the telemetry agent can reach the `lab-runner` collection endpoint.

### Telemetry & Drift Detection

The `lab-runner/telemetry_payload.py` script builds a topology JSON by reading `inventory.json`, merging metadata, and optionally collecting live telemetry. For worker-01, the default metadata path applies:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

Since no services are defined, the expected-services list remains empty. The drift flag (`drift: present`) is raised because the defined state says `active` but the detected state says `unreachable` — the discovery pipeline cannot confirm the node is alive.

### Bringing worker-01 Online

To resolve drift and activate the node:

1. **Network boot** — Ensure PXE/DHCP infrastructure serves the Alpine diskless image to worker-01's MAC address.
2. **SSH access** — Verify the SSH port from `inventory.json` is reachable and key-based auth is configured.
3. **Telemetry registration** — Confirm the node appears in discovery scans and transitions `detected` status from `unreachable` to `active`.
4. **Role assignment** — Once stable, the `diskless-alpine-worker` role should be confirmed at runtime.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` future role is promoted to `defined`, the following steps apply:

- Add service entries to `profile_infra.yaml` under `worker-01.services.defined` with unit names, ports, and `state: enabled`.
- Provision ephemeral or network-backed storage for SeaweedFS volume data.
- Create a systemd unit or container entry for the SeaweedFS volume server process.
- Update `inventory.json` with the new service metadata so telemetry can track it.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same API for storing and retrieving files. |
| **SSH** | Secure Shell — a protocol for remotely logging into and controlling a machine over an encrypted connection. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | A mismatch between what the operator *intends* (defined state) and what the machine *actually shows* (detected state). Drift signals misconfiguration, downtime, or unmanaged changes. |
| **Telemetry** | Automated collection of status data from machines — in this lab, used to detect reachability, running services, and loaded models. |
| **Systemd** | The init system and service manager on most modern Linux distributions. Services are defined as `.service` unit files that systemd starts, stops, and monitors. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files. It provides an S3-compatible API and is often used for object storage in homelab and production clusters. |
| **Diskless** | A node with no local storage for the OS. It boots entirely from a network image and runs in RAM, making it fast to deploy and easy to replace. |
| **IaC** | Infrastructure as Code — the practice of defining and managing infrastructure (servers, networks, services) through machine-readable config files rather than manual setup. |
| **RAM** | Random Access Memory — volatile memory. Data is lost on reboot, which is acceptable for diskless/stateless nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:02 AM EST.*
