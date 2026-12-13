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

### Endpoint

| Property | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Taxonomy

The profile uses a three-state role model consistent with the rest of the cluster:

- **Defined** — operator-authored intent (authoritative). Currently: `diskless-alpine-worker`.
- **Detected** — machine-observed reality (read-only, refreshed by discovery). Currently matches defined.
- **Future** — planned work, excluded from drift calculations. Currently: `seaweedfs-volume`.

### Services

No services are defined, detected, or planned at the systemd unit level. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will still enumerate any services that appear in the node's `services.defined` list and flag them for monitoring. The `expected_services` array is empty, so no service-level health checks are active.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network infrastructure for boot. The exact PXE/DHCP configuration is managed outside `profile_infra.yaml` — typically via a dedicated PXE server or netboot service on the cluster's management network. The node's Alpine OS image is served over the network and loaded into RAM at boot.

### Ports & Connectivity

Since no services are defined, there are **no application ports** to wire. The only expected network surface is:

- **SSH** — on `${INVENTORY.worker-01.ssh_port}` for remote administration.

### Systemd Units

No systemd units are declared. The node's init system (`${INVENTORY.worker-01.init}`) handles only base OS services. If future workloads are added, they would follow the cluster's standard pattern: define the unit name, port, and state in `profile_infra.yaml` under `worker-01.services.defined`, then deploy via Ansible playbooks from `~/homelab-iac`.

### Ansible & IaC Integration

The node is registered (`registered: true`) in the cluster inventory, meaning Ansible playbooks can target it. The `homelab-iac` repo's inventory source (`~/homelab-iac/inventory.json`) holds the canonical IP, SSH port, and hardware details. Any playbook that iterates over registered nodes will include `worker-01` automatically.

### Planned: SeaweedFS Volume

The `future` role `seaweedfs-volume` indicates intent to run a [SeaweedFS](https://github.com/seaweedfs/seaweedfs) volume server on this node. When activated, this would:

- Add a new systemd unit (e.g., `seaweedfs-volume.service`) to `services.defined`.
- Open a volume server port (typically 8080 for volume, 9333 for master).
- Provide distributed, erasure-coded object storage to the cluster.

This role is explicitly excluded from drift calculations until promoted to `defined`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **IaC** | Infrastructure as Code — managing servers and network config through version-controlled files rather than manual setup. |
| **SSH** | Secure Shell — encrypted remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — a complete domain address like `worker-01.lab.local`. |
| **Drift** | The gap between what you *intended* a system to be (defined) and what it *actually is* (detected). Zero drift means perfect alignment. |
| **Diskless** | A node with no local storage for the OS; it boots and runs entirely from network-served images in RAM. |
| **SeaweedFS** | An open-source distributed object storage system designed for high performance and scalability, often used as an S3-compatible alternative. |
| **S3** | Simple Storage Service — Amazon's object storage API, now a de facto standard for storage interfaces. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages how services start, stop, and restart. |
| **Telemetry** | Automated collection of metrics and status data from systems for monitoring and reporting. |
| **TLA** | Three-Letter Acronym — an abbreviation made of initial letters (e.g., SSH, IaC). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:39 PM EST.*
