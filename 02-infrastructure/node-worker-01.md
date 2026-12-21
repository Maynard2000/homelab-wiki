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

### Hardware

All hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`):

| Spec | Value |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved at boot time from the inventory file rather than being hardcoded. The `profile_infra.yaml` schema (version `1.0`) references `inventory_source: ~/homelab-iac/inventory.json` as the single source of truth for all node endpoints and specs.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Lifecycle

The node's role is tracked across three states per the `state_semantics` in `profile_infra.yaml`:

| State | Meaning | worker-01 Value |
|---|---|---|
| `defined` | Operator-authored intent; authoritative | `diskless-alpine-worker` |
| `detected` | Machine-observed reality; read-only | `diskless-alpine-worker` |
| `future` | Planned work; excluded from drift | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is explicitly excluded from drift calculations. This means the node will not be flagged as drifted when it lacks SeaweedFS — it is simply a planned capability.

### Services

The services block is empty across all three categories:

- **Defined:** `[]` — no services are declared in the profile.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no services are planned beyond the role expansion.

This contrasts sharply with nodes like `agx-orin`, which runs `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080). worker-01 is intentionally blank.

---

## Deployment & Wiring

### Telemetry Integration

The telemetry pipeline in `lab-runner/telemetry_payload.py` processes worker-01 through `_merged_meta()`. For nodes without explicit metadata, the function applies a default:

```python
default(host, {
    "role_badge": "WORKER",
    "purpose": "Cluster node.",
    "expected_services": []
})
```

The function then iterates over `services.defined` entries, extracting `unit` or `name` fields to build the `expected_services` list. Since worker-01 has no defined services, its expected-services list remains empty — telemetry will not alert on missing units.

### Topology & Discovery

The `build_topology_json()` function reads `inventory.json` and merges telemetry data. worker-01 appears in the topology as a registered node (`registered: true`). Discovery confirms its status as `active` with no drift, meaning the node is reachable and its runtime state matches the profile.

### Network Boot & Diskless Operation

As a diskless Alpine node, worker-01 relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. No systemd units, Docker containers, or persistent services are configured. The node's `init` and `docker` fields are templated from inventory, indicating these are resolved at provisioning time rather than being fixed in the profile.

### Future: SeaweedFS Volume

The planned `seaweedfs-volume` role would transform worker-01 into a distributed object storage node. SeaweedFS provides an S3-compatible API with horizontally-scalable volume servers. When activated, this would require:

- A new service definition in `profile_infra.yaml` (e.g., `seaweedfs-filer` or `seaweedfs-volume`).
- Network storage or RAM-backed volume directories.
- Port exposure for S3 [API](/glossary#api) and filer endpoints.

Until then, worker-01 remains a clean, stateless compute resource available for ephemeral workloads.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads its OS image over Ethernet at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing and retrieving files. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain suffix. |
| **Drift** | The difference between what the operator *intends* (`defined`) and what the machine is *actually doing* (`detected`). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed storage system designed for large-scale small files. It provides S3-compatible object storage and a POSIX-like filer, scaling horizontally across many volume servers. |
| **Init system** | The first process (PID 1) that starts on boot and manages all other services. Common examples: `systemd`, `OpenRC` (used by Alpine), `runit`. |
| **Telemetry** | Automated collection of runtime data (status, services, models loaded) from nodes, used for monitoring and drift detection. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files (like YAML) rather than manual setup. |
| **RAM disk** | A portion of RAM treated as a block device. Diskless nodes run entirely from RAM, so all data is lost on reboot — fast but ephemeral. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Popular in containers and diskless setups due to its ~5

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:14 AM EST.*
