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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hard-coding IPs, RAM sizes, or OS versions into the declarative manifest.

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

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current obligation.

### Services

No services are defined, detected, or planned at this time. The node is a clean slate — no systemd units, no Docker containers, no listening ports.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not been onboarded into the cluster's discovery and management pipeline. Until registration is complete, the telemetry collector (`lab-runner/telemetry_payload.py`) will not observe it in live topology builds, and the node will continue to show as `unreachable` in drift detection.

### Telemetry & Drift Detection

The telemetry pipeline in `lab-runner/telemetry_payload.py` reads `inventory.json`, merges metadata from `_merged_meta()`, and collects live telemetry when `live=True`. Because `worker-01` is unregistered and unreachable, it appears in the topology with no detected services and no runtime role confirmation. The drift flag (`drift: present`) is raised because the defined state says `active` but the detected state says `unreachable`.

To resolve drift:

1. **Register the node** — set `registered: true` in `profile_infra.yaml` once the node is physically present and network-reachable.
2. **Verify endpoint** — confirm the IP, SSH port, and FQDN in `inventory.json` match the actual boot-time network configuration.
3. **Run discovery** — trigger a telemetry collection cycle to populate `detected` fields.

### Planned Service Bringup

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server unit (systemd or Docker)
- Network exposure for S3-compatible API traffic
- Integration with the cluster's distributed storage topology

Follow the **Service Bringup SOP** (`homelab-iac/docs/runbooks/service-bringup-sop.md`) for the standard procedure: define the service in `profile_infra.yaml`, deploy the unit, verify detection, and confirm drift clears.

### Comparison with Cluster Peers

| Node | Role | Status | Drift |
|---|---|---|---|
| `agx-orin` | edge-ai-worker | unreachable | present |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | active | none |
| `worker-01` | diskless-alpine-worker | unreachable | present |

`maynard-Z170N-Gaming-5` is the only node currently in full alignment. Both `agx-orin` and `worker-01` show drift due to unreachable detected states.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol for booting a machine over the network without a local disk. |
| **RAM** | Random Access Memory — volatile memory; a diskless node runs entirely here. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely used as a compatibility standard. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`). |
| **Drift** | The difference between *defined* (intended) state and *detected* (observed) state. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files. |
| **SOP** | Standard Operating Procedure — a documented step-by-step process for routine tasks. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three or more initial letters. |
| **SeaweedFS** | An open-source distributed object storage system designed for horizontal scalability. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. |
| **Telemetry** | Automated collection of runtime data from nodes for monitoring and drift detection. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:38 AM EST.*
