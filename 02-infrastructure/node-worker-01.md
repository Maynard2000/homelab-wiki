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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly into the node definition.

| Spec | Source Template |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Definitions

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned at this time. The node is a blank slate for workload assignment.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management pipeline. Until registration is complete, the node will remain in `unreachable` status during telemetry collection.

### Telemetry & Discovery

The `lab-runner/telemetry_payload.py` script collects node metadata and builds a topology JSON from `inventory.json`. For `worker-01`, the telemetry collector will report:

- **Role badge:** `WORKER` (default for unclassified nodes)
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

Because the node is unreachable, no live telemetry is returned. The drift flag (`drift: present`) is raised because the defined state (`active`) does not match the detected state (`unreachable`).

### Bringing the Node Online

To resolve drift and bring `worker-01` into alignment:

1. **Verify network boot** — confirm PXE/DHCP is serving the Alpine diskless image to the node's MAC address.
2. **Check inventory.json** — ensure `worker-01` has valid `ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, and `docker` entries.
3. **Set `registered: true`** in `profile_infra.yaml` once the node is reachable and validated.
4. **Run discovery** — trigger the telemetry collector to confirm the node reports back with its role badge and hardware specs.
5. **Re-evaluate drift** — once detected state matches defined state, drift should clear to `none`.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container
- Network-accessible storage targets (or local RAM-backed volumes)
- A systemd unit or equivalent service definition added to `services.defined`
- Port assignments documented in the profile

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **RAM** | Random Access Memory — volatile memory; data is lost on power-off. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.homelab.local`) that uniquely identifies a host on a network. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. |
| **Diskless** | A node with no local storage; it boots and runs entirely from network-served images and RAM. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with S3-compatible object storage. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual configuration. |
| **Telemetry** | Automated collection of metrics and status data from nodes for monitoring and reporting. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., RAM, SSH). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:39 AM EST.*
