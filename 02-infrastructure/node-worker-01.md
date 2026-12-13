# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data migration concerns.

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

Defined and detected states are in full alignment — no drift.

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments.

| Property | Source |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field resolves to an Alpine Linux netboot image. The init system and Docker availability are inventory-driven, allowing the same profile template to work whether the node runs a minimal init or a container-aware runtime.

### Endpoint & Network Identity

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three endpoint fields are templated from `inventory.json`, so the node's IP, SSH port, and fully-qualified domain name are resolved at render time rather than hardcoded. This is consistent with the homelab's Infrastructure-as-Code pattern where `profile_infra.yaml` declares *what* and `inventory.json` declares *where*.

### Services

The node has an empty service manifest:

- **Defined:** `[]` — no services are declared in the profile.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no services are planned yet.

This is intentional. `worker-01` is a raw compute slot. When workloads are assigned, they will appear first in the `future` list, then be promoted to `defined` with a `name`, `port`, `unit`, and `state` entry — following the same pattern used on `agx-orin` (e.g., `qdrant.service` on port `6333`, `raphael-rag.service` on port `8002`).

### Telemetry & Role Badge

The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node not explicitly overridden. The `build_topology_json()` function reads `inventory.json`, merges metadata, and optionally collects live telemetry. `worker-01` will appear in the topology graph with its `diskless-alpine-worker` badge and zero expected services until workloads are assigned.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot (PXE/DHCP/TFTP or equivalent) to load its Alpine Linux image into RAM on each startup. The specific boot mechanism is managed outside `profile_infra.yaml` — the profile only declares the node's identity, roles, and expected state.

### Registration in the IaC Pipeline

The node is registered (`registered: true`) in `profile_infra.yaml`, which means:

1. **Discovery** will probe its endpoint via SSH and report detected state.
2. **Drift detection** compares `defined` vs. `detected` roles and services. Currently both match — no drift.
3. **Telemetry collection** includes `worker-01` in topology exports via `build_topology_json()`.

### Planned Expansion: SeaweedFS Volume

The `future` role `seaweedfs-volume` signals that this node is earmarked to become a distributed storage volume server. When activated, the deployment would involve:

- Adding a `seaweedfs` service entry under `services.defined` with the appropriate port, systemd unit, and `enabled` state.
- Ensuring the node has sufficient RAM to serve as a volume server (since all data is ephemeral, replication across multiple diskless workers would be critical).
- Updating `inventory.json` with any new endpoint or port details.

No playbooks, systemd units, or port mappings exist for `worker-01` today — it is a clean slate awaiting assignment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network automatically. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol often used during network boot to deliver kernel images. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lan`). |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state on a node. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files, with S3-compatible access. |
| **Systemd unit** | A service definition file managed by `systemd`, Linux's init system, controlling how a program starts and runs. |
| **Telemetry** | Automated collection of metrics and status data from nodes for monitoring and topology mapping. |
| **Role badge** | A label assigned to a node describing its function in the cluster (e.g., `diskless-alpine-worker`). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:01 PM EST.*
