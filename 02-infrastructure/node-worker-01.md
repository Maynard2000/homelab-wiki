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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the manifest.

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

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically merge any `services.defined` entries into the node's `expected_services` list during topology builds, so adding a service to the YAML will propagate to monitoring without manual intervention.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management plane. Until registration is complete, the node will remain in `unreachable` state from the perspective of automated telemetry and drift detection.

### Bringing the Node Online

Based on the cluster's standard workflow:

1. **Network boot** — Configure PXE/DHCP to serve the Alpine Linux diskless image to the node's MAC address.
2. **Inventory entry** — Ensure `inventory.json` contains a `worker-01` key with `ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, and `docker` fields populated.
3. **Profile render** — Run the IaC pipeline to expand `${INVENTORY.worker-01.*}` templates into `profile_infra.yaml`.
4. **Registration** — Set `registered: true` in the node's YAML block once the node is reachable and verified.
5. **Service assignment** — When ready to assign workloads (e.g., SeaweedFS volume server), add entries under `services.defined` with `name`, `port`, `unit`, and `state` fields.

### Drift Resolution

Current drift (`defined: active` vs. `detected: unreachable`) will resolve automatically once the node is powered on, network-booted, and reachable via SSH. The discovery pipeline will update `detected` status and role observations on the next telemetry cycle.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect a new service entry under `services.defined` with a SeaweedFS volume server unit (likely `seaweedfs.service` or similar) listening on a designated port. This would position `worker-01` as a distributed storage node in the cluster's object-storage tier.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot an OS over the network without a local disk. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.homelab.local`). |
| **Drift** | The divergence between *defined* state (operator intent) and *detected* state (observed reality). Drift signals misconfiguration or unreachable nodes. |
| **SeaweedFS** | An open-source distributed object storage system offering an S3-compatible API with horizontal scalability. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now a de facto standard for S3-compatible storage systems. |
| **RAM disk** | A portion of RAM used as if it were a block device — here, the entire OS runs in memory with no persistent writes. |
| **Telemetry** | Automated collection of runtime metrics and state from cluster nodes, used for monitoring and drift detection. |
| **Stateless** | A node that stores no persistent data locally; all state is either ephemeral (RAM) or remote (network storage). |
| **Profile render** | The process of expanding template variables (e.g., `${INVENTORY.worker-01.ip}`) into concrete values using the inventory source. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:34 AM EST.*
