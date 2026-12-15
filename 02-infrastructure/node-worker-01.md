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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — no hardcoded IPs, RAM sizes, or OS versions in the profile itself.

| Spec | Source Template |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which are `registered: true` and actively reporting.

### Role Roadmap

| Phase | Role | Status |
|---|---|---|
| Current (defined) | diskless-alpine-worker | Active intent |
| Detected | *(none)* | Unreachable |
| Future | seaweedfs-volume | Planned |

The `seaweedfs-volume` future role would transform this node from a generic compute worker into a dedicated **SeaweedFS** volume server — a distributed, S3-compatible object store. This is a natural fit for a diskless node if paired with remote or network-attached storage targets, or if the node gains ephemeral block devices at boot.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script assigns a default role badge of `WORKER` and purpose of `"Cluster node."` to nodes without explicit metadata. Since `worker-01` has no detected services, the telemetry collector will report it with an empty `expected_services` list. The `build_topology_json()` function reads from `inventory.json` and merges metadata — until `worker-01` is registered and reachable, it will appear in topology maps as an unreachable node with no live telemetry.

---

## Deployment & Wiring

### Bringing the Node Online

Since `worker-01` is currently `unreachable` with `drift: present`, the first step is resolving connectivity. The standard path:

1. **Verify network boot** — confirm PXE/DHCP is serving the Alpine diskless image to the node's MAC address.
2. **Check inventory.json** — ensure `${INVENTORY.worker-01.ip}`, `${INVENTORY.worker-01.ssh_port}`, and `${INVENTORY.worker-01.fqdn}` resolve to real, reachable values.
3. **Set `registered: true`** — once the node is reachable and SSH-accessible, flip the registration flag in `profile_infra.yaml` so discovery and telemetry begin tracking it.

### Service Deployment (Future)

No services are currently defined. When the `seaweedfs-volume` role is activated, the expected pattern (based on other nodes like `agx-orin`) is:

- Define the service entry under `services.defined` with `name`, `port`, `unit`, and `state`.
- Create a corresponding systemd unit (e.g., `seaweedfs-volume.service`).
- The telemetry collector will then detect the running unit and populate `services.detected`.

### Drift Resolution

Drift is present because `defined: active` but `detected: unreachable`. The `state_semantics` in `profile_infra.yaml` clarify:

- **defined** = operator-authored intent; authoritative.
- **detected** = machine-observed reality; read-only, refreshed by discovery.

Drift will clear once the node becomes reachable and its detected state aligns with the defined state. No manual override is needed — just restore connectivity.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means any system that speaks the same HTTP API for storing and retrieving objects. |
| **SSH** | Secure Shell — a protocol for encrypted remote login to a machine over a network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), as opposed to a short hostname. |
| **Drift** | A mismatch between what the operator *intends* a system to look like (defined) and what it *actually* looks like (detected). Drift signals configuration gaps or outages. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed object store that provides an S3-compatible API. It's designed for millions of files and high throughput. |
| **Systemd unit** | A service definition file (`.service`) managed by systemd, Linux's init system. Units declare how to start, stop, and monitor a program. |
| **Telemetry** | Automated collection of runtime data (status, services, metrics) from machines, used for monitoring and topology mapping. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable config files rather than manual processes. |
| **Diskless** | A node with no local boot disk. It loads its OS entirely into RAM from a network source, making it stateless and fast to re-provision. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:26 PM EST.*
