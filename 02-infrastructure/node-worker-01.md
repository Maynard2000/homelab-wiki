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

Hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`) via variable substitution:

| Spec | Value (template ref) |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved at boot time from the inventory JSON rather than being hardcoded. This keeps `profile_infra.yaml` portable across hardware swaps — replace the physical box, update the inventory entry, and the profile reflects the change without editing node definitions.

### Endpoint

| Field | Template Reference |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three are resolved from `inventory.json` at profile-load time. The node is marked `registered: true`, meaning discovery and telemetry pipelines will include it in topology scans.

### Services

The services block is intentionally empty across all three states:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no planned services yet (the `seaweedfs-volume` role is listed under `roles.future`, not `services.future`).

This is a clean-slate node. When services are eventually assigned, they will follow the same pattern used on other cluster nodes (e.g., `agx-orin`): a `name`, `port`, `unit` (systemd unit file), and `state` (`enabled` or `on-demand`).

### Role Roadmap

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `seaweedfs-volume` future role signals a planned transition from a generic compute worker to a **distributed object storage node** running SeaweedFS. When activated, this would involve defining a `seaweedfs-filer` or `seaweedfs-volume` systemd unit, exposing S3-compatible API ports, and updating the profile's `services.defined` block accordingly.

---

## Deployment & Wiring

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) processes `worker-01` through `build_topology_json()`. Because the node has no explicit metadata beyond its role badge, the pipeline applies its default:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

The `expected_services` list is built by iterating over `services.defined` entries. Since worker-01's list is empty, the telemetry payload will report zero expected services — a clean signal that the node is idle by design, not by failure.

### Drift Detection

Drift is calculated by comparing `roles.defined` against `roles.detected`, and `services.defined` against `services.detected`. For worker-01, both comparisons yield exact matches, so `status.drift` is `none`. The `future` state is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`.

### Network Boot & Diskless Operation

As a diskless Alpine node, worker-01 relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The `init` and `docker` fields in the hardware spec indicate whether the node uses a traditional init system (OpenRC on Alpine) and whether container runtime is available. These are resolved from inventory at deploy time.

No systemd units, playbooks, or port mappings are currently wired for this node. When the `seaweedfs-volume` role is activated, expect:

- A new [systemd](/glossary#systemd) (or [OpenRC](/glossary#openrc)) unit for the [SeaweedFS](/glossary#seaweedfs) volume server.
- Port definitions added to `services.defined` in the profile.
- Inventory entries for the node's IP and [SSH](/glossary#ssh) port to remain stable for cluster registration.

### Adding Services (Future)

When services are assigned, follow the pattern established by other nodes. For example, `agx-orin` defines services like:

```yaml
services:
  defined:
  - name: qdrant
    port: '6333'
    unit: qdrant.service
    state: enabled
```

Worker-01 would adopt the same structure. The `state` field distinguishes always-on (`enabled`) from on-demand (`on-demand`) services. The telemetry pipeline will automatically pick up new entries and include them in `expected_services` for monitoring.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. "S3-compatible" means any system that speaks the same HTTP API for storing and retrieving objects. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | The difference between what the operator *intends* a system to look like (`defined`) and what it *actually* looks like (`detected`). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed object storage system designed for massive scale. It provides an S3-compatible API and is ideal for homelabs needing cheap, scalable file/object storage across multiple nodes. |
| **Init** | The first process started at boot (PID 1). On Alpine Linux, this is typically OpenRC; on most other distros, it's systemd. Determines how services are managed. |
| **Telemetry** | Automated collection of metrics and state from systems. In this lab

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:11 AM EST.*
