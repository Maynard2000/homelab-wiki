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

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's current bare state.

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`):

| Spec | Value (templated) |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

The OS is Alpine Linux — chosen for its minimal footprint (~5 MB base), musl libc, and `busybox` init, which aligns with the diskless philosophy. The init and Docker fields are parameterised, meaning the node's init system (likely OpenRC) and container runtime support are declared but not yet resolved from inventory.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All endpoint values are inventory-templated. The node is **not registered** (`registered: false`), meaning it has not yet been onboarded into the active discovery or management pipeline.

### Roles

| Phase | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. SeaweedFS is a distributed object store with an S3-compatible API. When this role activates, worker-01 will host volume servers that replicate data across the cluster, providing horizontally-scalable blob storage. Per the `profile_infra.yaml` state semantics, future roles are **excluded from drift calculations** — they represent planned work, not current intent.

### Services

No services are defined, detected, or planned at this time:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This is a clean slate. When services are added, they will follow the pattern used by other cluster nodes (e.g., `agx-orin` defines `qdrant` on port 6333, `raphael-rag` on 8002, and `llama-server` on 8080, each with a corresponding systemd unit).

---

## Deployment & Wiring

### Registration & Discovery

The node is currently **unregistered** and **unreachable**. To bring it online:

1. **Inventory registration** — Add the node's IP, SSH port, FQDN, and hardware specs to `~/homelab-iac/inventory.json`. Set `registered: true` in `profile_infra.yaml`.
2. **Network boot** — Configure PXE/DHCP to serve the Alpine Linux netboot image. The node should boot into RAM with no persistent root filesystem.
3. **SSH access** — Ensure the SSH port declared in inventory is open and the node accepts key-based authentication from the management host.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) will pick up worker-01 once it's reachable. The `build_topology_json()` function reads `inventory.json`, merges metadata via `_merged_meta()`, and collects live telemetry. Until the node responds, it will appear with the default badge:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

Once the node is reachable and its services are enumerated, the pipeline will extract `expected_services` from the `services.defined` block in `profile_infra.yaml`, matching unit names or service names.

### Drift Resolution

Drift is currently **present** because `status.defined` is `active` but `status.detected` is `unreachable`. Per the state semantics in `profile_infra.yaml`:

- **Defined** = operator-authored intent; authoritative.
- **Detected** = machine-observed reality; read-only, refreshed by discovery.

To resolve drift, the node must become reachable so that discovery can confirm its runtime state matches the defined intent. The Service Bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`) governs the process for bringing new services online on a node — once worker-01 is reachable and services are assigned, that SOP should be followed.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, worker-01 will need:

- A SeaweedFS volume server binary or container
- Network connectivity to the SeaweedFS master servers
- Sufficient RAM for in-memory volume indexing
- A systemd unit (or equivalent) for lifecycle management

No ports, units, or configurations for this role are defined yet — they remain in the `future` state and will be added to `profile_infra.yaml` when the work is planned.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. "S3-compatible" means any system that speaks the same API. |
| **SSH** | Secure Shell — a protocol for encrypted remote login to a machine over a network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | A mismatch between what the operator *intends* a system to look like (defined) and what it *actually* looks like (detected). Drift signals that something has changed or a system is unreachable. |
| **SeaweedFS** | An open-source distributed file system and object store designed for billions of files. It provides an S3-compatible API and is commonly used in homelabs for scalable blob storage. |
| **Alpine Linux** | A security-oriented, lightweight

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:00 AM EST.*
