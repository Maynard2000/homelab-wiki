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

Hardware specs are templated through the inventory variable system (`${INVENTORY.worker-01.*}`), meaning the actual model, RAM, OS, init system, and Docker availability are resolved at profile-render time from `inventory.json`. This keeps `profile_infra.yaml` portable across hardware revisions.

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

| Field | Source Variable |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The defined and detected roles match exactly, confirming zero configuration drift. The future role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`.

### Services

No services are currently defined, detected, or planned in the `services` block. The node is a blank slate. When services are added, the telemetry pipeline will automatically merge them into `expected_services` by iterating over `services.defined` entries and extracting `unit` or `name` fields.

---

## Deployment & Wiring

### Network Boot

As a diskless Alpine node, `worker-01` relies on PXE boot (or equivalent network boot mechanism) to load its kernel and initramfs into RAM. The specific boot infrastructure (DHCP relay, TFTP server, iPXE chain) is managed outside this node's YAML definition and lives in the broader network configuration.

### Telemetry Integration

The node is registered (`registered: true`) and discovered by the telemetry pipeline. The `telemetry_payload.py` script reads `inventory.json`, merges node metadata, and builds a topology JSON. For worker-01, since no explicit services are defined, the default metadata applies:

- **Role badge:** `WORKER`
- **Purpose:** `"Cluster node."`
- **Expected services:** `[]`

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, the node will need:

1. A [SeaweedFS](/glossary#seaweedfs) volume server binary or container deployed at boot (via [initramfs](/glossary#initramfs) overlay or network-mounted rootfs).
2. A defined service entry in `profile_infra.yaml` with port, unit name, and state.
3. Network connectivity to other cluster nodes for replication and S3 gateway access.

No systemd units, playbooks, or port mappings are currently configured for this node. All deployment artifacts will be introduced when the seaweedfs-volume role transitions from `future` to `defined`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine fetches a boot image via DHCP and TFTP. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard for storing files via HTTP REST calls. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain suffix. |
| **Drift** | The difference between what the operator *intends* (defined state) and what the machine *actually runs* (detected state). Zero drift means perfect alignment. |
| **RAM disk** | A portion of volatile memory (RAM) used as if it were a block device. Data is lost on power-off, making it ideal for stateless nodes. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files, with an S3-compatible API layer. |
| **Initramfs** | Initial RAM filesystem — a temporary root filesystem loaded into memory during boot, used before the real root filesystem is mounted. |
| **TFTP** | Trivial File Transfer Protocol — a simple, low-overhead file-transfer protocol commonly used during network boot to deliver kernel images. |
| **DHCP** | Dynamic Host Configuration Protocol — the network protocol that assigns IP addresses to devices automatically when they join a network. |
| **Telemetry** | Automated collection of runtime metrics and state from machines, used here to detect drift and build cluster topology maps. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:12 AM EST.*
