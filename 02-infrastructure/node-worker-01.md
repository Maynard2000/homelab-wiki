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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly into the declarative manifest.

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
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a future SeaweedFS volume server that would add distributed, S3-compatible object storage to the cluster.

### Services

No services are defined, detected, or planned at this time. The node is intentionally bare. When workloads are assigned, they will be declared under `services.defined` with a `name`, `port`, `unit` (systemd unit), and `state` (`enabled` or `on-demand`), following the same pattern used on `agx-orin` (e.g., `qdrant.service` on port 6333, `llama-server.service` on port 8080).

---

## Deployment & Wiring

### Registration

The node is currently **not registered** (`registered: false`). Registration in the homelab inventory means the node has been provisioned, network-booted, and is discoverable by the telemetry pipeline. Until registration completes, the node will appear as `unreachable` in discovery scans and will not report runtime telemetry.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) reads `inventory.json`, merges node metadata, and builds a topology JSON. For `worker-01`, the default metadata payload assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty)

The telemetry collector iterates over `services.defined` entries, extracting unit names or service names to populate `expected_services`. Since `worker-01` has no defined services, the expected list remains empty. Once services are declared, the telemetry pipeline will automatically pick them up and compare them against detected runtime state.

### Drift Resolution

Drift is currently `present` because the defined status is `active` but the detected status is `unreachable`. To resolve drift:

1. **Provision the node** — ensure PXE boot or equivalent network boot is configured and the node can reach the network.
2. **Register in inventory** — update `inventory.json` with the node's actual IP, SSH port, and FQDN so discovery can reach it.
3. **Verify discovery** — run the telemetry collector in live mode (`build_topology_json(live=True)`) to confirm the node transitions from `unreachable` to `active`.
4. **Confirm role detection** — once reachable, the node should self-report its `diskless-alpine-worker` role, clearing role drift.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container deployed at boot (likely via an initramfs hook or network-mounted script, given the diskless architecture).
- A `services.defined` entry in `profile_infra.yaml` specifying the volume server's port, systemd unit (or equivalent), and desired state.
- Network connectivity to the cluster's SeaweedFS master servers for volume registration and replication.

Because the node is diskless, all SeaweedFS data will be ephemeral unless backed by remote storage (e.g., a distributed filesystem or object store). This must be factored into the replication strategy — volume replication across multiple diskless workers would provide redundancy without local persistence.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from the network instead of a local disk. Essential for diskless nodes like `worker-01`. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry-standard interface for storing and retrieving data objects over HTTP. SeaweedFS provides S3-compatible storage. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), including both hostname and domain suffix. |
| **Drift** | The difference between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Drift signals misconfiguration, downtime, or unmanaged changes. |
| **SeaweedFS** | An open-source distributed storage system designed for storing large amounts of small files. It provides S3-compatible object storage and horizontal scalability. |
| **Initramfs** | Initial RAM filesystem — a temporary root filesystem loaded into memory during boot. Diskless nodes use initramfs to bootstrap their environment before mounting network resources. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (like `profile_infra.yaml`) rather than manual processes. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., PXE, S3, FQDN). |
| **Systemd unit** | A service definition file used by systemd (the init system on most Linux distributions) to manage processes, their dependencies, and their lifecycle. |
| **Telemetry** | Automated collection and transmission of data from remote or isolated devices — here, the periodic gathering of node status, roles,

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:53 PM EST.*
