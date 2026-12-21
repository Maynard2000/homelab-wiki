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
| Status (detected) | active |
| Drift | none |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | diskless-alpine-worker |

Defined and detected states are fully aligned — **no drift is present**. The node is reachable by discovery, and its runtime role matches the operator-authored intent. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's bare state.

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated through the inventory variable system (`${INVENTORY.worker-01.*}`), meaning the actual values are resolved at deploy time from `~/homelab-iac/inventory.json`. This keeps `profile_infra.yaml` portable across hardware revisions.

| Property | Source Variable |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Property | Source Variable |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (runtime) | `diskless-alpine-worker` |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the state semantics in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, providing the cluster with a distributed, S3-compatible object store — a natural fit for a diskless node that can serve as a pure data-plane endpoint.

### Services

No services are currently defined, detected, or planned in the `services` block. The node is a clean slate. When services are added, they will follow the same schema used across the cluster:

```yaml
services:
  defined:
  - name: <service-name>
    port: '<port>'
    unit: <service>.service
    state: enabled
```

The telemetry collector (`telemetry_payload.py`) iterates over `services.defined`, extracts unit names, and appends them to the `expected_services` list for monitoring.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs. The node has no local disk, so all provisioning is ephemeral. Key considerations:

- **DHCP/TFTP** must be available on the management network to serve the boot image.
- **Init system** is templated via `${INVENTORY.worker-01.init}` — likely OpenRC (Alpine default) rather than systemd.
- **Docker** support is templated via `${INVENTORY.worker-01.docker}`, indicating container workloads are anticipated.

### Inventory Integration

The node is registered (`registered: true`) in `profile_infra.yaml` and resolved through the inventory source at `~/homelab-iac/inventory.json`. The IaC repo lives at `~/homelab-iac`. All endpoint and hardware values use variable interpolation, so changes to the node's IP, hardware, or OS only require updating `inventory.json` — no edits to the profile file.

### Telemetry & Drift Detection

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects live data from all registered nodes and compares detected state against defined state. For `worker-01`:

- **Role detection** confirms `diskless-alpine-worker` is active at runtime.
- **Service detection** returns an empty list, matching the empty `services.detected` array.
- **Drift** is `none` — the node is behaving exactly as declared.

If the node becomes unreachable, the telemetry pipeline will flag drift and the status dashboard will reflect the discrepancy between `defined: active` and a missing or stale `detected` state.

### Planned Expansion: SeaweedFS

When the `seaweedfs-volume` future role is activated, the node will require:

1. A SeaweedFS volume server binary or container image.
2. A systemd (or OpenRC) unit file for the volume server process.
3. Network connectivity to the cluster's SeaweedFS master servers.
4. Sufficient RAM to buffer volume operations (since there is no local disk).

This expansion would transform `worker-01` from a generic compute worker into a dedicated data-plane node within the cluster's storage tier.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means any system that speaks the same HTTP API for storing and retrieving objects. |
| **IaC** | Infrastructure as Code — the practice of declaring server configs, roles, and services in version-controlled files (like YAML) rather than clicking through GUIs. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including the domain suffix (e.g., `worker-01.lab.local`). |
| **Drift** | The gap between what the operator *declared* should be running (defined) and what is *actually* running (detected). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files. It provides an S3-compatible API and is often used for object storage in homelabs and clusters. |
| **OpenRC** | Alpine Linux's default init system — the first process that starts on boot and manages services. Lighter than systemd. |
| **Init** | Short for "initialization system" — the software that boots the OS and starts/manages background services. |
| **Telemetry** | Automated collection of runtime data (status, services, roles) from nodes, used to detect drift and populate dashboards. |
| **TLA** | Three-Letter Acronym — any abbreviation formed from the initial letters of a phrase (e.g., PXE, S3, IaC). |

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:47 PM EST.*
