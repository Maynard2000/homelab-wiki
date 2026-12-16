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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hard-coding IPs, RAM sizes, or OS versions directly into the manifest.

| Spec | Source Template |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| **Defined** | `diskless-alpine-worker` |
| **Detected** | *(none — node unreachable)* |
| **Future** | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current requirement.

### Services

No services are defined, detected, or planned at this time. The telemetry collector (`lab-runner/telemetry_payload.py`) will automatically merge any `expected_services` from the node entry and cross-reference them against `services.defined` entries during topology builds. Since both lists are empty, the node contributes no service-level telemetry.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the active discovery or management pipeline. To bring it online:

1. **Network boot** — Configure PXE/DHCP to serve the Alpine diskless image to the node's MAC address.
2. **Inventory entry** — Ensure `inventory.json` contains a `worker-01` key with resolved values for `ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, and `docker`.
3. **Profile render** — Run the IaC pipeline to expand `${INVENTORY.worker-01.*}` templates in `profile_infra.yaml`.
4. **Discovery** — Once reachable, the discovery agent should detect the node and populate `roles.detected` and `services.detected`, clearing drift.

### Drift Remediation

Drift is currently `present` because `status.defined` is `active` but `status.detected` is `unreachable`. The standard bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`) governs the process for transitioning a node from unmanaged to managed state. Follow the SOP to validate connectivity, confirm role assignment, and register any services.

### Telemetry Integration

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json`, merges metadata (including role badges and expected services), and produces a topology snapshot. `worker-01` will appear in this topology once its inventory entry is populated and the node is reachable.

### Future: SeaweedFS Volume Role

When the `seaweedfs-volume` role is activated, expect:

- A SeaweedFS volume server process running on the node
- New entries in `services.defined` with a port and systemd unit
- Potential S3-compatible API exposure for cluster-wide object storage

This role would transform `worker-01` from a pure compute node into a storage participant, leveraging its diskless nature for ephemeral volume storage that can be re-provisioned on reboot.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **SOP** | Standard Operating Procedure — a documented step-by-step process for completing a routine task. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a compatibility standard. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable config files rather than manual processes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.lab.local`). |
| **Drift** | A mismatch between *defined* (intended) state and *detected* (observed) state in the cluster inventory. |
| **Diskless** | A node that boots and runs entirely from network-served images and RAM, with no persistent local storage. |
| **SeaweedFS** | An open-source distributed file system providing S3-compatible object storage with horizontal scalability. |
| **Telemetry** | Automated collection of runtime metrics and state data from cluster nodes for monitoring and topology mapping. |
| **RAM** | Random Access Memory — volatile memory; data is lost on power-off, ideal for stateless/diskless nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:56 AM EST.*
