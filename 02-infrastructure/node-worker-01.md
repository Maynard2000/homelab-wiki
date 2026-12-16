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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hard-coding IPs, RAM sizes, or OS versions directly into the node definition.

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
| Defined (intent) | `diskless-alpine-worker` |
| Detected (runtime) | *(none — unreachable)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current requirement.

### Services

The node has **no services defined, detected, or planned** at this time. The telemetry collector (`lab-runner/telemetry_payload.py`) will automatically merge any future service entries from `profile_infra.yaml` into the node's `expected_services` list during topology builds, so adding a service to the YAML is sufficient to propagate it to monitoring.

---

## Deployment & Wiring

### Registration Status

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been enrolled in the cluster's discovery and configuration-management pipeline. Bringing it online requires:

1. **Network boot setup** — PXE/DHCP configuration to deliver the Alpine Linux netboot image.
2. **Inventory entry** — Populate `~/homelab-iac/inventory.json` with the node's actual IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
3. **Profile render** — Run the IaC tooling to resolve `${INVENTORY.worker-01.*}` templates into concrete values in `profile_infra.yaml`.
4. **Flip `registered` to `true`** — Once the node is reachable and verified, mark it registered so discovery can begin polling.

### Drift Resolution

Currently `drift: present` because the defined state says `active` but the detected state says `unreachable`. Once the node boots and becomes reachable, discovery will update the `detected` fields. If the detected role matches `diskless-alpine-worker`, drift should clear to `none`.

### Telemetry Integration

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json`, merges node metadata (including role badges and expected services), and produces a topology snapshot. Until `worker-01` is reachable, it will appear in the topology with an unreachable status and no live telemetry.

### Planned Expansion: SeaweedFS

When the `seaweedfs-volume` future role is activated, expect:

- A SeaweedFS volume server process running on the node.
- New service entries in `profile_infra.yaml` under `worker-01.services.defined` with a port, unit name, and state.
- The node transitioning from a bare compute resource to a storage participant in the cluster.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine requests an IP via DHCP, downloads a boot image via TFTP, and runs entirely from RAM. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), as opposed to a short hostname. |
| **IaC** | Infrastructure as Code — the practice of defining and managing infrastructure (servers, networks, services) through machine-readable config files rather than manual setup. |
| **Drift** | A mismatch between the *defined* (intended) state of a node and its *detected* (actual) state. Drift signals that something has changed or a system is not behaving as documented. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system that provides S3-compatible object storage and a POSIX-like file system. Often used for storing large numbers of small files. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry-standard interface for storing and retrieving data objects over HTTP. |
| **RAM** | Random Access Memory — volatile, fast memory used while a system is running. A "diskless" node runs entirely from RAM; all state is lost on reboot. |
| **Stateless** | A design principle where a system retains no persistent data between sessions or reboots. Any required state is stored externally (e.g., in a database or remote volume). |
| **Systemd unit** | A service definition file used by the systemd init system on Linux to describe how to start, stop, and monitor a process. |
| **Topology** | The structural map of a network or cluster — which nodes exist, how they connect, what roles they serve, and what services they run. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:10 AM EST.*
