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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative profile.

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

### Role Definitions

| Category | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned in the current profile. The node is intentionally bare — any future service assignments (e.g., a SeaweedFS volume server) would be added to the `services.defined` block and managed via systemd units or containers.

---

## Deployment & Wiring

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been fully onboarded into the cluster's discovery and management pipeline. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reachable.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) reads `inventory.json` and collects live or cached telemetry for each node. Because `worker-01` is unreachable, its telemetry entry will reflect a stale or missing state. The `build_topology_json()` function will include the node in the topology output but with no live metrics.

### Drift Resolution

Drift is present because the defined state says `active` but the detected state says `unreachable`. To resolve:

1. **Verify network boot** — confirm PXE/DHCP is serving the correct Alpine image to the node's MAC address.
2. **Check inventory.json** — ensure `${INVENTORY.worker-01.ip}` and `${INVENTORY.worker-01.ssh_port}` are correct and the node is reachable on the network.
3. **Re-run discovery** — once reachable, the discovery process should update the `detected` fields in `profile_infra.yaml`, clearing drift.
4. **Register the node** — flip `registered: true` once the node is stable and under management.

### Ports & systemd

No ports or systemd units are currently assigned. When the `seaweedfs-volume` role is activated, expect a new service entry with a dedicated port (commonly `8080` for SeaweedFS volume servers) and a corresponding `seaweedfs-volume.service` unit.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard. "S3-compatible" means a system speaks the same API as AWS S3. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution over a network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), as opposed to a short hostname. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Drift signals that something has changed or is misconfigured. |
| **Diskless** | A machine with no local storage for the OS; it boots and runs entirely from RAM and network resources. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with an S3-compatible API, often used for object storage in homelabs and clusters. |
| **systemd** | The default init system and service manager on most modern Linux distributions; it starts, stops, and monitors services. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning IT infrastructure through machine-readable definition files rather than manual processes. |
| **RAM** | Random Access Memory — volatile, fast working memory. A diskless node runs entirely in RAM; all state is lost on reboot. |
| **DHCP** | Dynamic Host Configuration Protocol — the network service that assigns IP addresses to devices automatically when they connect. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:38 AM EST.*
