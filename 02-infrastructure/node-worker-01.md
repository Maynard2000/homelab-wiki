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

Hardware specs are templated through the inventory variable system (`${INVENTORY.worker-01.*}`), meaning the actual model, RAM, OS, init system, and Docker availability are resolved at render time from `~/homelab-iac/inventory.json`. This keeps `profile_infra.yaml` portable across heterogeneous hardware without hardcoding values.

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
| **Defined** | `diskless-alpine-worker` |
| **Detected** | `diskless-alpine-worker` |
| **Future** | `seaweedfs-volume` |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When `seaweedfs-volume` is activated, the node will host SeaweedFS volume server daemons, contributing distributed object storage capacity to the cluster.

### Services

Currently empty across all three states:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

No systemd units, containers, or network listeners are declared or observed. The telemetry collector (`telemetry_payload.py`) iterates `services.defined` to build the `expected_services` list for topology JSON; for worker-01 this yields an empty set, confirming the node is intentionally idle.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless Alpine node, worker-01 relies on network boot (PXE/iPXE) to load its kernel and [initramfs](/glossary#initramfs). The root filesystem is mounted as a RAM-based overlay ([tmpfs](/glossary#tmpfs) or similar), ensuring no writes persist across reboots. Any persistent data must be directed to remote mounts ([NFS](/glossary#nfs), iSCSI, or — in the future — [SeaweedFS](/glossary#seaweedfs) S3 buckets).

### Telemetry Integration

The node is registered in `~/homelab-iac/inventory.json` and is picked up by the `build_topology_json()` function in `lab-runner/telemetry_payload.py`. Because no explicit metadata overrides exist for worker-01, the telemetry pipeline applies its default:

```python
default(host, {
    "role_badge": "WORKER",
    "purpose": "Cluster node.",
    "expected_services": []
})
```

This ensures the node appears in topology dashboards and drift reports without requiring manual annotation.

### Drift Monitoring

Drift is computed by comparing `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. For worker-01, both comparisons yield zero divergence (`drift: none`). The discovery pipeline confirms the node is reachable and its runtime state matches intent.

### Planned Expansion: SeaweedFS

When the `seaweedfs-volume` future role is promoted to `defined`, the following changes are expected:

1. A `seaweedfs` service entry will appear under `services.defined` with a volume server unit and port.
2. The node will require network-attached storage or local RAM-backed volumes for chunk data.
3. [Drift](/glossary#drift) monitoring will activate for the new service unit.

No playbooks or systemd units are currently deployed for this role — it remains in planning state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a de facto standard for distributed storage. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `worker-01.lab.local`). |
| **tmpfs** | A temporary filesystem residing in RAM; data is lost on reboot. |
| **Drift** | The divergence between operator-defined intent (`defined`) and machine-observed reality (`detected`). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system offering S3-compatible object storage and a POSIX-like file system. |
| **Telemetry** | Automated collection of runtime metrics and state from cluster nodes, used for dashboards and drift detection. |
| **Init system** | The first process (PID 1) that boots the OS and manages services — e.g., systemd, OpenRC, BusyBox init. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Role badge** | A short label assigned to a node describing its primary function within the cluster (e.g., `WORKER`, `diskless-alpine-worker`). |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:36 AM EST.*
