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

Hardware specifications are parameterised through the inventory system. All values resolve from `inventory.json` at runtime via `${INVENTORY.worker-01.*}` references:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

This indirection keeps `profile_infra.yaml` portable — the same profile can describe different physical hardware by swapping inventory values.

### Endpoint

| Field | Source |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Lifecycle

The node's role is tracked across three states per the `state_semantics` block in `profile_infra.yaml`:

- **Defined** — operator-authored intent; authoritative. Currently: `diskless-alpine-worker`.
- **Detected** — machine-observed reality; read-only, refreshed by discovery. Currently: `diskless-alpine-worker`.
- **Future** — planned work; excluded from drift calculations. Currently: `seaweedfs-volume`.

Because defined and detected match, drift is `none`. The `future` role is intentionally excluded from drift math — it represents a roadmap item, not a discrepancy.

### Services

The services arrays are empty across all three states:

```yaml
services:
  defined: []
  detected: []
  future: []
```

The telemetry collector (`telemetry_payload.py`) iterates over `services.defined` entries, extracting `unit` and `name` fields to build an `expected_services` list. With an empty array, no systemd units are expected or monitored on this node. When services are eventually defined, they will follow the same schema used on other nodes — `name`, `port`, `unit`, `state`.

---

## Deployment & Wiring

### Network Boot & Registration

As a diskless node, `worker-01` does not carry a local OS image. Boot is handled via network provisioning (PXE boot or equivalent). The node registers itself in the cluster inventory (`inventory.json`), which `profile_infra.yaml` references as its `inventory_source`.

### Telemetry Integration

The telemetry pipeline picks up `worker-01` through `build_topology_json()`, which reads the inventory JSON and merges metadata. Since no explicit metadata is authored for this node beyond its profile entry, the default fallback applies:

```python
default(host, {
    "role_badge": "WORKER",
    "purpose": "Cluster node.",
    "expected_services": []
})
```

This ensures the node appears in topology dashboards and health reports even in its bare state.

### Planned: SeaweedFS Volume

The `future` role `seaweedfs-volume` signals a planned deployment of [SeaweedFS](https://github.com/seaweedfs/seaweedfs) — a distributed, S3-compatible object store. When activated, this would involve:

1. Defining a systemd unit (e.g., `seaweedfs-volume.service`) in the `services.defined` array.
2. Assigning a port and state (`enabled`).
3. Updating the `future` array to remove the role (promoting it to `defined`).

No playbooks, systemd units, or port assignments exist yet for this node. The service bringup would follow the cluster's standard operating procedure (`docs/runbooks/service-bringup-sop.md`).

### Drift Monitoring

Drift detection compares `defined` vs. `detected` roles and services. For `worker-01`, both are aligned. Any change to the node's runtime state (e.g., a service starting unexpectedly) would surface as drift in the next telemetry cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image over Ethernet at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same API, so tools written for AWS S3 work against it. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including the domain, e.g., `worker-01.lab.home`. |
| **Drift** | A mismatch between what the operator *intends* (defined) and what the machine *actually is* (detected). Zero drift means intent and reality agree. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system that provides S3-compatible object storage, HDFS-like file storage, and a Filer layer. Designed for billions of files. |
| **Systemd unit** | A service definition file managed by `systemd`, Linux's init system. Units declare what to start, when, and how to restart on failure. |
| **Telemetry** | Automated collection of runtime data (status, services, roles) from machines, used for monitoring and dashboards. |
| **Init system** | The first process started at boot (PID 1). It manages all other processes. Common choices: `systemd`, `OpenRC`, `runit`. Alpine Linux typically uses `OpenRC` or `busybox init`. |
| **Diskless node** | A machine with no local boot disk. It loads its OS into RAM over the network, making it fast to replace and immune to disk corruption. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:19 AM EST.*
