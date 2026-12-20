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

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically harvest any `services.defined` entries from the node YAML and merge them into the expected-services list for topology reporting. Since the list is empty, the node contributes no service-level telemetry.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management plane. Until registration is complete, the node will remain in `unreachable` state during automated discovery sweeps, and drift will persist.

### Bringing the Node Online

Based on the cluster's standard operating procedure (`homelab-iac/docs/runbooks/service-bringup-sop.md`), the typical bringup path involves:

1. **Network boot** — PXE or equivalent to load Alpine Linux into RAM.
2. **Inventory registration** — Add the node's concrete values (IP, RAM, hardware model, OS version, init system, Docker availability) to `~/homelab-iac/inventory.json` so the template variables resolve.
3. **Profile render** — Run the IaC tooling to expand `${INVENTORY.worker-01.*}` placeholders into `profile_infra.yaml`.
4. **Set `registered: true`** — Flip the flag in the node YAML once the node is reachable and verified.
5. **Discovery validation** — Confirm the telemetry collector can reach the node and that `status.detected` transitions from `unreachable` to `active`, clearing drift.

### Ports & systemd

No ports or systemd units are currently assigned. Once the `seaweedfs-volume` role is activated, expect a new service entry with a dedicated port and a corresponding systemd unit (or Docker container, depending on the `docker` inventory value). The telemetry payload builder will pick up any new `services.defined` entries automatically.

### Playbooks & Automation

The node participates in the cluster's topology JSON generation via `build_topology_json()` in `lab-runner/telemetry_payload.py`. This function reads `inventory.json`, merges node metadata (including role badges and expected services), and produces a consolidated topology view. Until the node is reachable, it will appear in the topology with `unreachable` status and no live telemetry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **RAM** | Random-Access Memory — volatile memory; data is lost on power-off. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a compatibility standard. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files rather than manual configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.lab.local`). |
| **Drift** | A mismatch between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). |
| **Telemetry** | Automated collection of runtime metrics and state from cluster nodes for monitoring and reporting. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed object store with an S3-compatible API. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox — ideal for diskless/RAM-booted nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:14 PM EST.*
