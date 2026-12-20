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

All hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at deploy time from the central `inventory.json` file. This is standard practice for diskless nodes whose exact hardware may vary across re-imaging events.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Phase | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. This means the current drift (`present`) is driven solely by the defined-vs-detected mismatch on status and roles, not by the planned seaweedfs expansion.

### Services

No services are defined, detected, or planned in the current YAML. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When services are eventually assigned, they will follow the pattern used by other cluster nodes (e.g., `agx-orin` defines `qdrant` on port `6333`, `raphael-rag` on `8002`, and `llama-server` on `8080`).

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not been onboarded into the active discovery and management pipeline. Registration would involve:

1. Adding the node's IP, SSH port, and FQDN to `inventory.json`.
2. Ensuring the telemetry collector (`lab-runner/telemetry_payload.py`) can reach the node and pull live state.
3. Confirming the node appears in `build_topology_json()` output with correct metadata.

### Drift Resolution

Drift is currently `present` because:

- **Defined status:** `active` — the operator intends this node to be running.
- **Detected status:** `unreachable` — discovery cannot confirm the node is alive.
- **Defined roles:** `diskless-alpine-worker` — but no roles were detected at runtime.

To resolve drift, the node must be powered on, network-reachable, and discoverable by the telemetry pipeline. Once detected, the `detected` fields should populate and drift should clear to `none`.

### Telemetry Defaults

When `worker-01` lacks explicit metadata in the telemetry system, `telemetry_payload.py` applies these defaults:

```python
default(host, {
    "role_badge": "WORKER",
    "purpose": "Cluster node.",
    "expected_services": []
})
```

This ensures the node appears in topology reports even before full registration, preventing blind spots in cluster visibility.

### Future: SeaweedFS Volume

The planned `seaweedfs-volume` role will require:

- A SeaweedFS volume server binary or container.
- Network configuration for S3-compatible API access.
- Integration with the cluster's distributed storage layer.
- New service definitions in `profile_infra.yaml` with appropriate ports and systemd units.

Until then, `worker-01` remains a blank-slate compute resource.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol for booting a computer over a network without a local OS or disk. |
| **RAM** | Random Access Memory — volatile memory; data is lost on power-off. Diskless nodes run entirely here. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific node (e.g., `worker-01.lab.local`). |
| **Drift** | The mismatch between *defined* (operator intent) and *detected* (machine reality) states. Drift signals misconfiguration or downtime. |
| **Telemetry** | Automated collection of runtime data from nodes — status, services, roles — used to detect drift and build topology maps. |
| **SeaweedFS** | An open-source distributed file system with an S3-compatible API, designed for horizontal scaling of object storage. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **TLA** | Three-Letter Acronym — a shorthand term made of three capital letters (e.g., RAM, S3, PXE). |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:46 AM EST.*
