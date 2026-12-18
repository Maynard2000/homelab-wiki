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

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically harvest any `services.defined` entries whose `unit` field is populated and not templated, appending them to the node's `expected_services` list for monitoring.

---

## Deployment & Wiring

### Registration Status

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been onboarded into the active discovery and management loop. Contrast with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reporting.

### Drift Resolution

Drift is currently `present` because the defined state says `active` while the detected state says `unreachable`. To resolve:

1. **Verify network boot** — confirm PXE/DHCP is serving the Alpine diskless image to the node's MAC address.
2. **Check inventory.json** — ensure `worker-01` has a valid `ip`, `ssh_port`, and `fqdn` entry so the endpoint resolves.
3. **Run discovery** — once reachable, the discovery pass should detect the `diskless-alpine-worker` role and flip `detected` to `active`, clearing drift.

### Telemetry Integration

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json`, iterates all nodes, and merges metadata. For `worker-01`, the default metadata assigns:

- `role_badge`: `"WORKER"`
- `purpose`: `"Cluster node."`
- `expected_services`: `[]` (empty, matching the profile)

Once services are defined in `profile_infra.yaml`, the telemetry collector will pick them up automatically — no manual wiring needed.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, expect:

- A new service entry in `services.defined` with a SeaweedFS volume server unit.
- A dedicated port for the volume server (likely `8080` or a cluster-specific port).
- Persistent storage requirements that will conflict with the diskless model — this role likely requires either a local disk or a network-attached volume, representing an architectural pivot from the current stateless design.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local OS or disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.homelab.local`) identifying a host on a network. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (observed) state of a node. Indicates configuration has diverged from reality. |
| **Diskless** | A node that boots and runs entirely from RAM over the network, with no persistent local storage. |
| **SeaweedFS** | An open-source distributed object store providing an S3-compatible API, designed for horizontal scalability. |
| **S3** | Simple Storage Service — Amazon's object storage API, now a de facto standard for distributed storage interfaces. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three characters (e.g., PXE, S3, IaC). |
| **RAM** | Random Access Memory — volatile memory used for running workloads; cleared on reboot. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining a network automatically. |
| **MAC** | Media Access Control — a unique hardware identifier burned into a network interface, used for PXE boot targeting. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:51 PM EST.*
