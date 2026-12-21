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
| Status (detected) | active |
| Drift | none |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | diskless-alpine-worker |

Defined and detected states are fully aligned — **no drift is present**. The node is reachable by discovery, and its runtime role matches the operator-authored intent. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's bare state.

---

## Configuration & Components

### Hardware

Hardware specs are parameterised through the inventory variable system (`${INVENTORY.worker-01.*}`), meaning the actual model, RAM, OS, init system, and Docker availability are resolved at deploy time from `~/homelab-iac/inventory.json`. This keeps `profile_infra.yaml` portable across heterogeneous hardware.

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

| Field | Source Variable |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When `seaweedfs-volume` is promoted to `defined`, the node will host a SeaweedFS volume server — a distributed, S3-compatible object store — turning worker-01 from a pure compute node into a storage-compute hybrid.

### Services

Currently empty across all three states:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

No systemd units, no Docker containers, no listening ports. The telemetry collector (`telemetry_payload.py`) iterates `services.defined` to build an `expected_services` list; for worker-01 this list is empty, so no service-health alerts will fire.

---

## Deployment & Wiring

### Inventory Registration

The node is registered (`registered: true`) in `~/homelab-iac/inventory.json` and referenced in `profile_infra.yaml` under the `nodes:` key as `worker-01`. The IaC repo lives at `~/homelab-iac`, and the inventory snapshot timestamp (`2026-12-03T13:50:21Z`) confirms the node was captured in the latest discovery pass.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script:

1. Reads `inventory.json` to enumerate nodes.
2. Merges operator-authored metadata from `profile_infra.yaml` with live telemetry.
3. For nodes lacking explicit metadata, applies the default: `role_badge: "WORKER"`, `purpose: "Cluster node."`, `expected_services: []`.
4. Builds a topology JSON consumed by dashboards and drift-detection logic.

Worker-01's explicit `diskless-alpine-worker` role badge overrides the default `WORKER` badge, ensuring dashboards reflect its intended purpose.

### Drift Detection

Drift is computed by comparing `status.defined` vs. `status.detected`. For worker-01, both are `active` with `drift: none`. The `loaded_models` list is empty, confirming no inference workloads are running — consistent with its bare-worker designation.

### Planned Expansion: SeaweedFS

When the `seaweedfs-volume` future role is activated, the deployment will require:

1. Adding a `services.defined` entry with the SeaweedFS volume server unit name and port.
2. Ensuring the node has network-accessible storage targets (since it is diskless, SeaweedFS would likely operate as a gateway or use remote backends).
3. Updating `profile_infra.yaml` to promote the role from `future` to `defined`.

No systemd units or Ansible playbooks are currently wired for worker-01 beyond its registration and telemetry hooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry-standard protocol for storing files via HTTP. |
| **IaC** | Infrastructure as Code — managing servers and networks through declarative config files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `worker-01.lab.local`). |
| **Drift** | The difference between what an operator *intends* a system to look like (defined) and what it *actually* looks like (detected). |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with an S3-compatible API. |
| **Telemetry** | Automated collection of metrics and status data from running systems for monitoring and alerting. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start and stop. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox — popular for containers and diskless setups. |
| **Diskless** | A node with no local boot or storage media; the OS is loaded over the network and runs in RAM. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:33 PM EST.*
