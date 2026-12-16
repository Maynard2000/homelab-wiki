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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — no hardcoded IPs, hostnames, or RAM sizes in the profile itself.

| Spec | Source Template |
|---|---|
| Model / Hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

The node is **not registered** (`registered: false`), meaning it has not yet completed the registration handshake with the cluster's discovery layer. This is consistent with its `unreachable` detected status — the node either hasn't been powered on, hasn't completed PXE boot, or its network configuration hasn't been finalized.

### Endpoint

| Field | Template |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically populate `expected_services` from the node's `services.defined` list once entries are added — currently that list is empty, so the node contributes zero service endpoints to the topology map.

---

## Deployment & Wiring

### Network Boot & Registration

As a diskless node, `worker-01` depends on network infrastructure for boot:

1. **PXE/DHCP** — The node's NIC must be reachable by the cluster's DHCP/PXE server to obtain an IP and boot image.
2. **Registration** — Once booted, the node must complete registration (`registered: true`) to appear in discovery scans.
3. **SSH access** — The `ssh_port` template value must be provisioned in `inventory.json` and the node's firewall must permit inbound connections on that port.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) indicates the operator intends this node to be running, but discovery cannot reach it. Resolution steps:

1. Verify physical power and network connectivity.
2. Confirm PXE boot server is serving the correct Alpine image.
3. Check that `inventory.json` contains valid `ip`, `ssh_port`, and `fqdn` entries for `worker-01`.
4. Re-run discovery to update `detected` state.

### Telemetry Integration

The `telemetry_payload.py` script reads `inventory.json`, merges node metadata (including `role_badge` and `expected_services`), and builds a topology JSON. For `worker-01`, the default metadata assigns `role_badge: "WORKER"` and `purpose: "Cluster node."` with an empty service list. Once services are defined in `profile_infra.yaml`, they will automatically flow into the telemetry pipeline on the next collection cycle.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect:

- A SeaweedFS volume service entry added to `services.defined` with a dedicated port and systemd unit.
- Persistent storage requirements (the diskless constraint may need revisiting, or volumes may use remote/NFS-backed storage).
- Updated role detection once the service is running and discoverable.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically to devices joining a network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) identifying a specific host. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a compatibility standard for self-hosted storage like SeaweedFS. |
| **Drift** | A mismatch between the operator's *defined* intent and the *detected* reality of a node — signals misconfiguration or downtime. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed object storage system with an S3-compatible API. |
| **PXE Boot** | The process by which a diskless machine downloads its OS image over the network at power-on. |
| **RAM Disk** | A portion of RAM used as if it were a block device — ephemeral storage that vanishes on reboot. |
| **Stateless** | A design where a node carries no persistent data; any state is external or ephemeral. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable config files rather than manual setup. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three characters (e.g., PXE, SSH, S3). |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **NIC** | Network Interface Controller — the hardware (or virtual) network adapter in a machine. |
| **NFS** | Network File System — a protocol allowing a machine to mount remote directories as local storage. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:09 AM EST.*
