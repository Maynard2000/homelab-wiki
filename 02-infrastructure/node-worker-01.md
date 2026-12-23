# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine intended to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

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

### Hardware

Hardware specs are templated via the inventory variable system (`${INVENTORY.worker-01.*}`), meaning the actual model, RAM, OS, init system, and Docker availability are resolved at render time from `inventory.json`. This keeps `profile_infra.yaml` portable across hardware revisions — if the physical node is swapped, only the inventory file needs updating.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is also inventory-driven:

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Role(s) |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this role would transform worker-01 into a SeaweedFS volume server — a distributed, S3-compatible object store ideal for the cluster's ephemeral storage needs.

### Services

No services are currently defined, detected, or planned in the services block. The node is a clean slate. When services are added, they will follow the same schema used by other cluster nodes (e.g., `agx-orin`), specifying `name`, `port`, `unit`, and `state`.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, worker-01 relies on network boot (PXE/iPXE) to load its kernel and [initramfs](/glossary#initramfs). The root filesystem is mounted as a [RAM](/glossary#ram) disk ([tmpfs](/glossary#tmpfs) or similar), meaning:

- **No persistent writes** — all data is lost on reboot.
- **Fast provisioning** — the node can be powered on and operational without manual OS installation.
- **Remote dependency** — the [PXE](/glossary#pxe) server and any file-serving infrastructure ([TFTP](/glossary#tftp), HTTP, [NFS](/glossary#nfs)) must be available for the node to boot.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node state and merges it with metadata. For worker-01, since no explicit services are defined, the `expected_services` list remains empty. The pipeline's `build_topology_json()` function reads from `inventory.json` and threshold files to produce a live topology map. Worker-01 appears in this topology as an active node with no loaded models and no running services.

### Drift Detection

The cluster uses a **defined vs. detected** state model:

- **Defined** — operator-authored intent in `profile_infra.yaml` (authoritative).
- **Detected** — machine-observed reality, refreshed by discovery (read-only).
- **Future** — planned work, excluded from drift calculations.

Worker-01 currently shows `drift: none`, meaning the discovery process confirms the node is running exactly as declared. Any future service additions must be reflected in both the `defined` block and the actual systemd units on the node to avoid drift flags.

### Planned Expansion: SeaweedFS Volume Server

When the `seaweedfs-volume` future role is activated, worker-01 will need:

1. A [SeaweedFS](/glossary#seaweedfs) volume server binary or container deployed at boot (via initramfs or network-mounted overlay).
2. A [systemd](/glossary#systemd) unit (or equivalent) to manage the volume server process.
3. Network configuration for S3-compatible API access and intra-cluster replication.
4. Updates to `profile_infra.yaml` to move `seaweedfs-volume` from `future` to `defined` roles and add the corresponding service entry.

Until then, worker-01 remains a standby compute resource — available for on-demand workloads but not committed to any persistent service.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a computer to boot from a network interface rather than a local drive. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object stores. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.lab.local`). |
| **Drift** | The difference between declared (defined) state and observed (detected) state on a node. Zero drift means perfect alignment. |
| **tmpfs** | A temporary filesystem stored in RAM — fast but volatile; data is lost on reboot. |
| **SeaweedFS** | An open-source distributed object storage system designed for high performance and horizontal scaling, with S3-compatible API support. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init** | The initialization system (e.g., systemd, OpenRC) that starts and manages processes on a Linux system. Alpine Linux uses OpenRC by default. |
| **Telemetry** | Automated collection and transmission of node metrics and state data for monitoring and topology mapping. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., PXE, S3, IaC). |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:59 PM EST.*
