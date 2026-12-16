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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly in the node definition.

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

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a SeaweedFS volume server that would add distributed, S3-compatible object storage to the cluster.

### Services

No services are defined, detected, or planned at this time. The node is intentionally bare — a blank slate for workload assignment.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management pipeline. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reporting.

### Drift & Unreachability

The node's `status.detected` is `unreachable` while `status.defined` is `active`. This drift is expected for a diskless node that may be powered off, mid-provision, or not yet connected to the network. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, so `worker-01` will appear in topology reports even while offline.

### Bringing the Node Online

To resolve drift and bring `worker-01` into alignment:

1. **Populate inventory** — Ensure `~/homelab-iac/inventory.json` contains real values for all `${INVENTORY.worker-1.*}` templates (IP, SSH port, FQDN, hardware, RAM, OS, init, docker).
2. **Network boot** — Configure PXE/DHCP to serve the Alpine Linux diskless image to the node's MAC address.
3. **Register** — Set `registered: true` in `profile_infra.yaml` once the node is reachable.
4. **Verify discovery** — Run telemetry collection to confirm `status.detected` flips to `active` and `drift` clears to `none`.

No systemd units, port mappings, or Ansible playbooks are currently associated with this node. When the `seaweedfs-volume` future role is activated, expect a new service entry with a defined port, unit name, and state — following the same pattern used by `agx-orin` (e.g., `qdrant.service` on port `6333`, `llama-server.service` on port `8080`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image via DHCP/TFTP before the OS loads. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing and retrieving objects. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), as opposed to a short hostname. |
| **Drift** | The gap between *defined* state (what the operator intends) and *detected* state (what the machine actually shows). Drift means the two disagree. |
| **Diskless** | A machine with no local storage for the OS. It boots over the network and runs in RAM, making it stateless and easy to re-image. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files. It provides an S3-compatible API and is often used for object storage in homelabs. |
| **Telemetry** | Automated collection of metrics and status data from nodes. In this homelab, `telemetry_payload.py` gathers node health, roles, and services for topology reporting. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files (like YAML/JSON) instead of manual setup. |
| **Systemd** | The init system and service manager on most modern Linux distributions. It starts, stops, and monitors background services (called "units"). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Popular for containers and diskless setups due to its tiny footprint (~5 MB base). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:54 AM EST.*
