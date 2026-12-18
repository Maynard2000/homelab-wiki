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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable and avoids hardcoding IPs, RAM sizes, or OS versions directly in the node definition.

| Spec | Source Template |
|---|---|
| Model / Hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (runtime) | *(none — unreachable)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals that this node is earmarked to become a SeaweedFS volume server — a distributed, S3-compatible object store. Per the `state_semantics` block in `profile_infra.yaml`, future roles are **excluded from drift calculations**, so their absence today does not count against the node's health score.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically harvest any `services.defined` entries once they are added to the YAML, appending their unit names to the `expected_services` list for monitoring.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management plane. Until registration is complete, the node will remain in `unreachable` status from the telemetry collector's perspective.

### Drift Resolution

Drift is present because the defined state says `active` but the detected state says `unreachable`. To resolve:

1. **Network boot verification** — confirm PXE/DHCP is serving the Alpine diskless image to the node's MAC address.
2. **SSH reachability** — once booted, verify the node responds on `${INVENTORY.worker-01.ssh_port}`.
3. **Discovery agent** — ensure the telemetry collector (`lab-runner`) can reach the node to populate `detected` fields.
4. **Registration flag** — flip `registered: true` in `profile_infra.yaml` once the node is fully operational.

### Telemetry Integration

The `build_topology_json()` function in `telemetry_payload.py` reads `inventory.json` and merges node metadata. Once `worker-01` is reachable, its role badge (`WORKER` by default) and expected services will appear in the topology output. The default metadata assigns `purpose: "Cluster node."` and `expected_services: []` — both will update as the node's YAML is enriched.

### Planned Service: SeaweedFS Volume

When the `seaweedfs-volume` future role is activated, the deployment will require:

- A SeaweedFS volume server binary or container
- A systemd unit (e.g., `seaweedfs-volume.service`)
- A port definition added to `services.defined` in the node YAML
- Network connectivity to the cluster's master/topology servers for volume registration

No ports, units, or states are currently defined for this future service — they will be added to `profile_infra.yaml` when the role is promoted from `future` to `defined`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means any system that speaks the same HTTP API for storing and retrieving objects. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), as opposed to a short hostname. |
| **Drift** | The gap between *defined* state (what the operator intends) and *detected* state (what the machine actually shows). Drift signals misconfiguration, downtime, or unmanaged changes. |
| **Diskless** | A machine with no local boot drive. It loads its entire operating system into RAM over the network, making it stateless and immune to disk failure. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files. It provides an S3-compatible API and is commonly used for object storage in homelabs and clusters. |
| **Systemd unit** | A service definition file (`.service`) that tells Linux's init system how to start, stop, and monitor a program. |
| **Telemetry** | Automated collection of metrics and status data from machines, used for monitoring, dashboards, and drift detection. |
| **IaC** | Infrastructure as Code — managing servers and networks through declarative config files (like YAML) rather than manual setup, enabling version control and reproducibility. |
| **Init** | The first process that runs at boot (PID 1). Common init systems include `systemd`, `OpenRC`, and `runit`. Alpine typically uses OpenRC. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:25 PM EST.*
