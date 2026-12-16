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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly into the manifest.

| Spec | Source Template |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Definitions

| Category | Roles |
|---|---|
| **Defined** (intent) | `diskless-alpine-worker` |
| **Detected** (observed) | *(none)* |
| **Future** (planned) | `seaweedfs-volume` |

The `seaweedfs-volume` future role would transform this node into a distributed storage volume server, adding S3-compatible object storage capacity to the cluster. This is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Services

No services are defined, detected, or planned at this time. The node is a clean slate — a compute resource without workloads.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management pipeline. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are fully registered and reachable.

### Drift & Unreachability

The `drift: present` flag combined with `detected: unreachable` tells a clear story: the operator has declared this node `active` in intent, but the discovery system cannot reach it. Possible causes include:

- The node is powered off or not yet PXE-booted.
- Network configuration (IP, VLAN, or firewall) has not been finalized.
- The node has not been registered in the discovery tooling.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects node metadata and telemetry across the cluster. For `worker-01`, the default metadata assigns `role_badge: "WORKER"` and `purpose: "Cluster node."` with an empty `expected_services` list. The script merges defined services from `profile_infra.yaml` into the expected set — since `worker-01` has none, the expected services list remains empty.

### Bringing the Node Online

To resolve drift and bring `worker-01` into alignment:

1. **Populate inventory** — Ensure `inventory.json` contains concrete values for all `${INVENTORY.worker-01.*}` templates (IP, SSH port, FQDN, hardware model, RAM, OS, init, Docker).
2. **Register the node** — Set `registered: true` in `profile_infra.yaml` once the node is reachable.
3. **Verify discovery** — Confirm the node responds to discovery probes and that `detected` status transitions from `unreachable` to `active`.
4. **Assign services** — If workloads are to be scheduled, define them under `services.defined` with unit names, ports, and desired state.

### Ports & systemd

No ports or systemd units are currently assigned. When services are added (e.g., a seaweedfs volume server), they will follow the cluster convention: each service gets a named `unit` (e.g., `seaweedfs.service`), a `port`, and a `state` (`enabled` or `on-demand`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage systems. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.homelab.local`). |
| **Drift** | The divergence between *defined* state (operator intent) and *detected* state (machine-observed reality). |
| **Diskless** | A node with no local storage for the OS; it boots and runs entirely from RAM over the network. |
| **SeaweedFS** | An open-source distributed object storage system designed for horizontal scalability and S3 compatibility. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three characters (e.g., OS, IP, CPU). |
| **State Semantics** | The convention in `profile_infra.yaml` distinguishing `defined` (authoritative intent), `detected` (read-only observation), and `future` (planned, excluded from drift). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:42 PM EST.*
