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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the node definition.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none — node unreachable)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. When activated, `worker-01` would host SeaweedFS volume servers, contributing distributed, S3-compatible object storage to the cluster. This is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Services

No services are currently defined, detected, or planned in the `services` block. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically harvest any `services.defined` entries and merge them into the expected-services list for topology reporting. Once services are added to the node's YAML block, they will appear in `topology.json` without manual intervention.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management plane. To bring it online:

1. **Network boot** — Configure PXE/DHCP to serve the Alpine Linux diskless image to the node's MAC address.
2. **Inventory entry** — Ensure `inventory.json` contains a `worker-01` key with resolved values for `ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, and `docker`.
3. **Profile render** — Run the IaC pipeline to expand `${INVENTORY.worker-01.*}` templates into `profile_infra.yaml`.
4. **Discovery** — Once reachable, the telemetry collector (`collect_telemetry()`) should detect the node and populate `roles.detected` and `services.detected`, clearing drift.

### Drift Resolution

Drift is present because `status.defined` is `active` but `status.detected` is `unreachable`. The node is declared in intent but not observed at runtime. Resolution requires the node to boot, obtain network connectivity, and respond to discovery probes. No systemd units or port mappings need to be configured until services are defined.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the following will likely be added to the node's `services.defined` block:

- A SeaweedFS volume service unit (e.g., `seaweedfs-volume.service`)
- A designated port for volume server communication
- State set to `enabled`

The telemetry pipeline will then track it alongside other cluster services.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API standard, widely adopted as a compatibility target for self-hosted storage like SeaweedFS. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files rather than manual configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `worker-01.lab.local`). |
| **Drift** | A mismatch between *defined* (intended) state and *detected* (observed) state in the homelab inventory. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system providing S3-compatible object storage and a POSIX-like file system. |
| **Telemetry** | Automated collection of runtime data (service status, loaded models, reachability) used to populate the `detected` fields and topology reports. |
| **RAM disk** | A block of RAM used as if it were a disk drive — central to diskless operation since all writes are ephemeral. |
| **State semantics** | The three-tier model used in `profile_infra.yaml`: `defined` (operator intent), `detected` (observed reality), and `future` (planned work, excluded from drift). |

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:32 PM EST.*
