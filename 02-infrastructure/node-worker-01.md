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

Because the node is diskless, the OS field will reference a minimal Alpine image loaded via network boot. The init system is typically OpenRC (Alpine's default), though this is templated and resolved from inventory at render time.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three endpoint values are inventory-templated, so the actual IP, port, and fully-qualified domain name are resolved from `inventory.json` rather than hardcoded.

### Services

The node has **no services defined, detected, or planned** at this time:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This is intentional. `worker-01` is a raw compute slot. When workloads are assigned, they will be declared under `services.defined` in `profile_infra.yaml` with the standard schema: `name`, `port`, `unit`, and `state`. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will then pick up any running units and populate `services.detected` automatically.

### Role Roadmap

| Phase | Role | Purpose |
|---|---|---|
| Current | diskless-alpine-worker | Bare compute node |
| Future | seaweedfs-volume | Distributed S3 storage |

The `seaweedfs-volume` future role would transform this node into a storage server running SeaweedFS, providing the cluster with an S3-compatible object store. This role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml` — only `defined` and `detected` are compared.

## Deployment & Wiring

### Network Boot & Registration

As a diskless node, `worker-01` does not have a traditional OS installation. Its deployment lifecycle is:

1. **PXE boot** — the node requests an address and fetches a minimal Alpine Linux image over the network.
2. **Registration** — the node is declared in `profile_infra.yaml` with `registered: true`, making it visible to the cluster's topology and telemetry systems.
3. **Inventory resolution** — at render time, all `${INVENTORY.worker-01.*}` placeholders are replaced with concrete values from `inventory.json`.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script builds a topology JSON from `inventory.json` and merges metadata for each node. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty)

Since no services are defined, the telemetry collector will report the node as active but idle. When services are added in the future, the script will automatically include their unit names in the expected-services list.

### Ports & Firewall

No ports are currently declared for `worker-01`. When the `seaweedfs-volume` role is activated, expect standard SeaweedFS ports (e.g., 8333 for the master, 8080 for S3 API, 9333 for volume servers) to be declared in the `services.defined` block and opened on the host firewall accordingly.

### Systemd / Init

Because the node runs Alpine Linux, service management will use **OpenRC** rather than systemd. Any future service units will follow the pattern `name.service` with `state: enabled`, consistent with the schema used across the cluster. The `init` field in inventory will confirm the init system at render time.

### Drift Monitoring

The node's drift status is `none`, meaning the operator's declared intent (`defined`) matches the machine's observed reality (`detected`). The telemetry pipeline continuously checks this alignment. Any divergence — a service that should be running but isn't, or a role badge mismatch — would surface as a drift flag in the topology dashboard.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from the network instead of a local disk. The node downloads its OS image over the network during startup. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. A "S3-compatible" store like SeaweedFS speaks the same API, so tools written for AWS S3 work unchanged. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files. It provides an S3-compatible API and is commonly used in homelabs for object storage. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It manages services (start/stop/enable) similarly to systemd but with a smaller footprint. |
| **Drift** | The difference between what the operator has declared (`defined`) and what the machine is actually doing (`detected`). Zero drift means perfect alignment. |
| **IaC** | Infrastructure as Code — the practice of managing servers, networks, and services through declarative config files (like `profile_infra.yaml`) rather than manual setup. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., PXE, S3, IaC). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including both the hostname and the domain (e.g., `worker-01.homelab.local`). |
| **RAM disk** | A portion of RAM treated as a block device. Diskless nodes run entirely from RAM, so all data is ephemeral and lost on reboot. |
| **Telemetry** | Automated collection of metrics and state from machines. In this homelab, `telemetry_payload.py` gathers service status,

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:58 AM EST.*
