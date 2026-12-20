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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across nodes without hard-coding addresses or hardware details.

| Property | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Property | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been onboarded into the active discovery and telemetry pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, which are both `registered: true` and report live telemetry.

### Roles

| Phase | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned in the current profile. The node is a blank slate for workload assignment.

---

## Deployment & Wiring

### Telemetry & Discovery

The telemetry collector (`lab-runner/telemetry_payload.py`) reads `inventory.json`, iterates over all nodes, and merges metadata including `role_badge` and `expected_services`. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

Because the node is `registered: false` and currently `unreachable`, no live telemetry is collected. The topology JSON builder (`build_topology_json`) will include the node in its output but with no runtime data.

### Drift Detection

Drift is computed by comparing `defined` vs. `detected` states. For `worker-01`:

- **Defined status:** `active` (operator intent)
- **Detected status:** `unreachable` (discovery result)
- **Drift:** `present`

This drift flag signals that the node should be active per operator intent but is not responding to discovery probes. Resolution requires either bringing the node online or updating the defined state if the node is decommissioned.

### Bringing the Node Online

Per the Service Bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`), bringing a new node into service involves:

1. **Network boot & registration** — ensure PXE/DHCP is configured and the node can reach the inventory source.
2. **Inventory entry** — confirm `inventory.json` contains the correct IP, SSH port, FQDN, and hardware specs for `worker-01`.
3. **Profile update** — set `registered: true` in `profile_infra.yaml` once the node is reachable.
4. **Service assignment** — define any systemd units or Docker containers the node should run, then deploy via Ansible playbooks from `~/homelab-iac`.

### Planned Expansion: SeaweedFS

The `future` role `seaweedfs-volume` suggests the node will eventually run a SeaweedFS volume server, providing distributed object storage. When this role is activated, a corresponding service entry (with port, unit name, and state) should be added to the `services.defined` block in `profile_infra.yaml`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for compatible storage systems. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host. |
| **Drift** | The difference between what the operator *intends* (defined state) and what the machine *actually shows* (detected state). |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system with an S3-compatible API. |
| **Diskless** | A node with no local boot disk; the OS is loaded over the network and runs in RAM. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files rather than manual setup. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files for services. |
| **Telemetry** | Automated collection of runtime data (status, services, models) from nodes for monitoring and drift detection. |
| **Ansible** | An automation tool used to configure, provision, and manage servers across the cluster via playbooks. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:02 PM EST.*
