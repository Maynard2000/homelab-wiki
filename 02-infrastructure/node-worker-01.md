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

Network identity is likewise templated:

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a SeaweedFS volume server that would add distributed, S3-compatible object storage to the cluster.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically harvest any `expected_services` from the node's inventory entry and merge them into the topology JSON for dashboarding.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management plane. Until registration is complete, the node will remain in `unreachable` state during telemetry collection, and drift will persist.

### Bringing the Node Online

Based on the cluster's standard operating procedure (`homelab-iac/docs/runbooks/service-bringup-sop.md`), onboarding a new node involves:

1. **Network boot** — configure PXE/DHCP to serve the Alpine diskless image to the node's MAC address.
2. **Inventory entry** — ensure `inventory.json` contains the node's IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
3. **Profile render** — run the IaC tooling to expand `${INVENTORY.worker-01.*}` templates into `profile_infra.yaml`.
4. **Registration** — set `registered: true` in the node's YAML block once the node is reachable and verified.
5. **Discovery validation** — confirm that `status.detected` transitions from `unreachable` to `active` and that `drift` clears.

### Ports & systemd

No ports or systemd units are currently assigned. When the `seaweedfs-volume` future role is activated, expect a new service entry with a dedicated port (SeaweedFS volume servers typically use `8080`) and a corresponding `seaweedfs-volume.service` unit file.

### Telemetry Integration

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json`, merges node metadata (including `role_badge` and `expected_services`), and produces a topology snapshot. Until `worker-01` is reachable, it will appear in the topology with `unreachable` status and no live telemetry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **RAM** | Random-Access Memory — volatile working memory; lost on power-off. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a compatibility standard. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `worker-01.lan`). |
| **Drift** | The gap between *defined* intent (what the config says) and *detected* reality (what the machine actually reports). |
| **SeaweedFS** | An open-source distributed file system optimized for small files, offering an S3-compatible API. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Telemetry** | Automated collection of runtime metrics and status data from nodes. |
| **Diskless** | A machine with no local storage for the OS; it boots and runs entirely from network-served images in RAM. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:51 PM EST.*
