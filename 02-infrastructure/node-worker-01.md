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

All hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at deploy time from the central `inventory.json` file. This keeps `profile_infra.yaml` portable across hardware revisions.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

The node's network identity is also templated:

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Phase | Role(s) |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. This means the current drift (`defined: active` vs. `detected: unreachable`) is evaluated only against the `diskless-alpine-worker` role.

### Services

No services are defined, detected, or planned in the current YAML. The telemetry pipeline's `build_topology_json()` function iterates over `services.defined` to build an `expected_services` list — for worker-01, this list is empty. If services are added later (e.g., a seaweedfs volume server), they will be picked up automatically by the telemetry collector.

### Registration

The node is marked `registered: false`, meaning it has not yet completed the cluster registration handshake. This is consistent with its unreachable status — the node exists in the IaC definition but has not been brought online or acknowledged by the discovery pipeline.

---

## Deployment & Wiring

### Bringing the Node Online

Since worker-01 is diskless, deployment follows a network-boot model:

1. **PXE boot** — The node's NIC requests an address and boot image via DHCP/TFTP. Alpine Linux is loaded into a RAM disk.
2. **Inventory resolution** — The `${INVENTORY.worker-01.*}` variables in `profile_infra.yaml` must be populated in `~/homelab-iac/inventory.json` before the node can be fully provisioned.
3. **Registration** — Set `registered: true` in the profile once the node is reachable and has completed initial setup.

### Ports & Services

Currently no ports are defined. When the `seaweedfs-volume` role is activated, expect a new service entry with a dedicated port (typically `8333` for SeaweedFS volume servers) and a corresponding systemd unit.

### Drift Remediation

The current drift (`defined: active`, `detected: unreachable`) will clear once:

- The node is powered on and network-reachable.
- Discovery telemetry confirms the `diskless-alpine-worker` role at runtime.
- The `status.detected` field updates to `active` and `drift` resolves to `none`.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects live telemetry via `collect_telemetry()` and merges it with node metadata from `_merged_meta()`. For worker-01, the default fallback applies:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

This ensures the node appears in topology reports even while unreachable, tagged with its default worker identity.

### IaC Context

Worker-01 lives alongside other cluster nodes in `profile_infra.yaml`:

| Node | Role | Status |
|---|---|---|
| `agx-orin` | tier-2-deep-strategist | unreachable |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | active |
| `orin-nano` | *(registered)* | *(see profile)* |
| `worker-01` | diskless-alpine-worker | unreachable |

The inventory snapshot date is `2026-12-03T13:50:21Z`. All nodes share the same `schema_version: '1.0'` and reference `~/homelab-iac/inventory.json` as their inventory source.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **IaC** | Infrastructure as Code — the practice of defining servers, networks, and services in version-controlled text files (like YAML) rather than configuring them by hand. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, e.g., `worker-01.homelab.local`, including both hostname and domain. |
| **Drift** | A mismatch between what the operator *defined* should be running and what the machine is *actually* doing. Drift signals misconfiguration, downtime, or unmanaged changes. |
| **RAM disk** | A block of volatile memory (RAM) treated as a disk drive. Data is lost on reboot — ideal for stateless, ephemeral workloads. |
| **SeaweedFS** | An open-source distributed object storage system that provides an S3-compatible API. A `seaweedfs-volume` node stores file chunks across the cluster. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry-standard interface for storing and retrieving files via HTTP. |
| **systemd** | The init system and service manager on most modern Linux distributions. It starts, stops, and monitors services (units) at boot and runtime. |
| **Telemetry** |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:48 PM EST.*
