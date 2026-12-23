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

Hardware specs are parameterised through inventory variables, keeping the profile portable across different physical boards:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved at boot time from the inventory snapshot (`~/homelab-iac/inventory.json`). The `profile_infra.yaml` schema references these variables rather than hard-coding values, so the same profile works regardless of which physical machine is PXE-booting as worker-01.

### Endpoint

| Field | Source |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is registered (`registered: true`) and discoverable by the telemetry pipeline.

### Services

| Category | Count | Details |
|---|---|---|
| Defined | 0 | No services declared |
| Detected | 0 | None observed at runtime |
| Future | 0 | Planned role: `seaweedfs-volume` |

The empty service lists mean worker-01 is a **pure compute target** — it accepts workloads dispatched from other cluster nodes but hosts no persistent daemons of its own. When the `seaweedfs-volume` role is activated, it will run a SeaweedFS volume server, contributing distributed object storage capacity to the cluster.

### Role Lifecycle

```
defined ──────────► detected ──────────► future
diskless-alpine-worker   (match)         seaweedfs-volume
```

The `state_semantics` in `profile_infra.yaml` governs how these three layers interact:

- **[Defined](/glossary#defined)** — operator-authored intent; authoritative.
- **[Detected](/glossary#detected)** — machine-observed reality; read-only, refreshed by discovery.
- **[Future](/glossary#future)** — planned work; excluded from drift calculations.

Since defined and detected both report `diskless-alpine-worker`, drift is `none`. The `seaweedfs-volume` future role is correctly excluded from drift math.

---

## Deployment & Wiring

### Network Boot

As a diskless node, worker-01 relies on network boot infrastructure (PXE/DHCP/TFTP or similar) to load its Alpine Linux image into RAM on each power cycle. No [systemd](/glossary#systemd) units or persistent service files exist on the node itself — any workload execution is orchestrated externally.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node state and merges it with metadata. For worker-01, the pipeline:

1. Reads the node entry from `inventory.json`.
2. Applies the default metadata fallback: `role_badge: "WORKER"`, `purpose: "Cluster node."`, `expected_services: []`.
3. Iterates over `services.defined` to build the expected-services list — which is empty for this node.
4. Reports status as `active` with no drift.

### Planned: SeaweedFS Volume Server

When the `seaweedfs-volume` future role is promoted to defined, the deployment will require:

- A systemd unit (e.g., `seaweedfs-volume.service`) for the volume server process.
- Port configuration for the [SeaweedFS](/glossary#seaweedfs) volume gRPC and HTTP endpoints.
- Integration with the cluster's S3-compatible access layer.
- Updates to `profile_infra.yaml` to move the role from `future` to `defined` and declare the service.

No playbooks or [Ansible](/glossary#ansible) wiring currently target worker-01, consistent with its bare-worker status.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image via DHCP + TFTP. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing and retrieving objects. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | The difference between what the operator *intends* a system to look like (defined) and what it *actually* looks like (detected). Zero drift means intent and reality match. |
| **SeaweedFS** | An open-source distributed storage system designed for handling large amounts of small files. It provides an S3-compatible interface and horizontal scalability. |
| **Telemetry** | Automated collection of measurements or status data from remote systems — in this case, node health, running services, and loaded models. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. It manages daemons, boot sequences, and unit files. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol often used alongside PXE to deliver boot images to diskless clients. |
| **RAM disk** | A portion of RAM treated as a block device. Diskless nodes run entirely from RAM, so all data is ephemeral and lost on reboot. |

---
*Curated by Raphael from Git + RAG on 2026-12-23 12:46 AM EST.*
