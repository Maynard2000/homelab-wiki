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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hard-coding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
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

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Until registration flips to `true`, the node will not appear in live topology queries built by `build_topology_json()` in `lab-runner/telemetry_payload.py`, and its telemetry will not be collected.

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a SeaweedFS volume server that would add distributed, S3-compatible object storage to the cluster.

### Services

No services are defined, detected, or planned in the current manifest. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When services are added, they will follow the same pattern used on other nodes (e.g., `agx-orin`): a `name`, `port`, `unit` (systemd unit file), and `state` (`enabled` or `on-demand`).

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs. The root filesystem is mounted as a RAM disk (tmpfs), and any persistent state must be handled externally — either via network-attached storage or by writing to a remote service before shutdown.

### Telemetry & Discovery

The node's telemetry is handled by `lab-runner/telemetry_payload.py`. The `_merged_meta()` function reads `inventory.json` and enriches each node entry with a `role_badge` (defaulting to `"WORKER"`) and `expected_services`. For `worker-01`, the expected services list is empty, so the telemetry payload will report zero services.

The `build_topology_json()` function assembles the live cluster map. Because `worker-01` is `registered: false`, it may appear in the topology with a `detected` status of `unreachable` — which matches the current drift state.

### Drift Resolution

Drift is present because the defined state says `active` but the detected state says `unreachable`. To resolve:

1. **Verify network boot** — confirm PXE/DHCP is serving the correct Alpine image to `worker-01`'s MAC address.
2. **Check inventory.json** — ensure `${INVENTORY.worker-01.ip}`, `ssh_port`, and `fqdn` are populated with correct values.
3. **Flip registration** — once the node is reachable and discovery confirms it, update `registered: true` in `profile_infra.yaml`.
4. **Re-run discovery** — the next telemetry cycle should update `detected` status to `active` and populate `roles.detected` with `diskless-alpine-worker`.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A systemd unit (e.g., `seaweedfs-volume.service`) with a defined port and state.
- Network-attached or replicated storage for volume data (since the node itself is diskless).
- Addition to `services.defined` in `profile_infra.yaml` following the existing schema pattern.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), including both hostname and domain suffix. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing and retrieving objects. |
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot — ideal for diskless nodes that need fast, ephemeral scratch space. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (observed) state of a node. Drift signals that reality has diverged from the operator's plan. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files (like YAML) instead of manual setup. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files. It provides an S3-compatible API and scales horizontally. |
| **Systemd unit** | A configuration file that tells Linux's init system how to start, stop, and monitor a service. Named with a `.service` suffix. |
| **Telemetry** | Automated collection of metrics and status data from running systems, used for monitoring and drift detection. |
| **Init system** | The first process started at boot (PID 1) that manages all other processes. Common examples: `systemd`, `OpenRC`, `busybox init`. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:31 AM EST.*
