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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable and avoids hard-coding IPs, RAM sizes, or OS versions into the declarative manifest.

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
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | diskless-alpine-worker |
| Detected (observed) | *(none)* |
| Future (planned) | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` drives drift reporting.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically harvest any `expected_services` from the node's inventory entry and merge them into the topology JSON for dashboard consumption.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management plane. To bring it online:

1. **Network boot** — Configure PXE/DHCP to serve the Alpine Linux diskless image to the node's MAC address.
2. **Inventory entry** — Ensure `inventory.json` contains a `worker-01` key with resolved values for `ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, and `docker`.
3. **Profile render** — Run the IaC pipeline to expand `${INVENTORY.worker-01.*}` templates into `profile_infra.yaml`.
4. **Discovery** — Once reachable, the telemetry collector should detect the node and populate `roles.detected` and `services.detected`.

### Drift Resolution

Current drift (`defined: active` vs. `detected: unreachable`) will clear once the node boots and becomes reachable on the network. No manual intervention is needed beyond physical/network bringup.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, expect:

- A SeaweedFS volume server process running on the node
- New service entries in `services.defined` with a port and systemd unit
- Potential S3-compatible API exposure for cluster-wide object storage

This would complement the existing inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`) by providing a shared, distributed storage layer for model weights, datasets, and artifacts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.homelab.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled manifests rather than manual configuration. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a de facto standard for S3-compatible storage systems like SeaweedFS. |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and the machine's observed reality (`detected`). |
| **RAM disk** | A portion of RAM treated as a block device — used here as the root filesystem for diskless operation. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with S3-compatible API support. |
| **Telemetry** | Automated collection of runtime metrics and state from cluster nodes for monitoring and drift detection. |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system, controlling how daemons start and stop. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:17 PM EST.*
