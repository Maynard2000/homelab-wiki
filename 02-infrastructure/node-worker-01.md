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

All hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at deploy time from `inventory.json`. This is standard practice for diskless nodes whose hardware may change between reboots.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

The node's network identity is also fully templated:

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Definitions

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `seaweedfs-volume` future role would transform this node into a SeaweedFS volume server — a distributed, S3-compatible object store. This is a natural fit for a diskless node that can serve ephemeral storage slices and be replaced without data loss if volumes are replicated.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When services are eventually assigned, they will follow the same schema used across the cluster (e.g., `agx-orin`'s `qdrant`, `raphael-rag`, `llama-server` entries with `name`, `port`, `unit`, and `state` fields).

### Registration State

The node is **not registered** (`registered: false`). This means it has not been formally onboarded into the cluster's discovery and management plane. Contrast this with `maynard-Z170N-Gaming-5` and `orin-nano`, which are both `registered: true`.

---

## Deployment & Wiring

### Drift & Unreachable State

The node's `status.drift: present` flag indicates that the operator-defined intent (`active`) does not match the machine-observed reality (`unreachable`). Per the `state_semantics` in `profile_infra.yaml`:

- **Defined** = operator-authored intent; authoritative.
- **Detected** = machine-observed reality; read-only, refreshed by discovery.
- **Future** = planned work; excluded from drift calculations.

The node is defined as `active` but detected as `unreachable`. This means either the node is powered off, has a network issue, or has not yet completed its PXE boot sequence. Because it is also unregistered, discovery tooling may not be attempting to reach it at all.

### Telemetry Pipeline

The `lab-runner/telemetry_payload.py` script builds the cluster topology by reading `inventory.json`, merging metadata, and collecting live telemetry. For nodes without explicit metadata, it applies defaults:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

It also iterates over `services.defined` entries, extracting `unit` names (falling back to `name` if the unit field is empty or contains unresolved template variables like `${`). Since worker-01 has no defined services, its `expected_services` list remains empty.

### Bringing worker-01 Online

To resolve the drift and bring this node into active service:

1. **Register the node** — set `registered: true` in `profile_infra.yaml` and ensure its IP, SSH port, and FQDN are populated in `inventory.json`.
2. **Complete PXE boot** — verify the node can reach the PXE server, obtain a DHCP lease, and boot into Alpine Linux from RAM.
3. **Confirm discovery** — once reachable, the discovery pipeline should detect the node and populate `roles.detected` and `services.detected`.
4. **Assign services** — if the `seaweedfs-volume` role is activated, define the SeaweedFS volume server service with its port, systemd unit, and desired state.
5. **Verify drift clears** — after the node is reachable and its detected state matches the defined state, `status.drift` should transition from `present` to `none`.

### Cluster Context

worker-01 sits alongside these nodes in the homelab:

| Node | Role | Status |
|---|---|---|
| `agx-orin` | edge-ai-worker | unreachable |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | active |
| `orin-nano` | *(see profile)* | *(see profile)* |
| `worker-01` | diskless-alpine-worker | unreachable |

Only `maynard-Z170N-Gaming-5` is currently active and drift-free, running `llama-server` with `qwen2.5-coder-7b` on port 8080.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. SeaweedFS provides an S3-compatible layer. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain. |
| **Drift** | The mismatch between what the operator *wants* a machine to look like (defined) and what it *actually* looks like (detected). Drift signals misconfiguration or downtime. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:18 PM EST.*
