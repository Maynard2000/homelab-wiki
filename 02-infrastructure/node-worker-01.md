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

Hardware specs are parameterised through the inventory system. All values resolve from `inventory.json` via variable substitution:

| Spec | Value (resolved from inventory) |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are less critical than for persistent nodes like `agx-orin` (Jetson AGX Orin) or `maynard-Z170N-Gaming-5` (i7-6700K / GTX 1080 Ti). The node's ephemeral nature means it can run on modest hardware — the workload, not the box, is the constraint.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The endpoint is registered (`registered: true`) and discoverable by the telemetry pipeline. The `build_topology_json()` function in `telemetry_payload.py` reads `inventory.json`, iterates all nodes, and merges metadata — worker-01 appears in the topology with its role badge and expected services (currently an empty list).

### Services

```yaml
services:
  defined: []
  detected: []
  future: []
```

No services are defined, detected, or planned at the service level. This contrasts sharply with `agx-orin`, which runs `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080) as enabled systemd units. Worker-01 is intentionally blank — a clean slate awaiting workload assignment.

### Role Lifecycle

| Stage | Roles |
|---|---|
| Defined (intent) | diskless-alpine-worker |
| Detected (reality) | diskless-alpine-worker |
| Future (planned) | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this role would transform worker-01 into a SeaweedFS volume server — a distributed, S3-compatible object store. The diskless architecture is well-suited for this: SeaweedFS volumes can use ephemeral storage with replication across multiple volume nodes for durability.

---

## Deployment & Wiring

### Network Boot & Registration

As a diskless node, worker-01's deployment path differs from persistent nodes:

1. **[PXE](/glossary#pxe) boot** — the node fetches its [Alpine Linux](/glossary#alpine-linux) image over the network at power-on. No local bootloader or OS image exists.
2. **Inventory registration** — the node is declared in `profile_infra.yaml` with `registered: true` and endpoint variables pointing to `inventory.json`. This makes it visible to the telemetry pipeline and topology builder.
3. **Discovery** — the detection pipeline confirms the node is reachable and its runtime role matches `diskless-alpine-worker`. No drift means the node's actual state aligns with operator intent.

### Telemetry Integration

The `telemetry_payload.py` script processes worker-01 through the standard flow:

- `collect_telemetry()` gathers live data from registered nodes.
- `_merged_meta()` resolves the node's role badge. Since worker-01 has no explicit metadata beyond its YAML definition, the default fallback applies: `{"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []}`.
- `build_topology_json()` assembles the full cluster topology, including worker-01's status and service list (empty).

### No Systemd Units or Ports

Worker-01 has **no [systemd](/glossary#systemd) units** to manage and **no ports** to expose. This means:

- No `systemctl enable` or `systemctl start` commands are needed.
- No firewall rules or port mappings apply.
- No Ansible playbooks target this node for service configuration (unlike `agx-orin`, which has `qdrant.service`, `raphael-rag.service`, and `llama-server.service`).

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect:

- A [SeaweedFS](/glossary#seaweedfs) volume server binary or container deployed to the node.
- New service definitions in `profile_infra.yaml` under `services.defined` with a unit name and port.
- Potential integration with the cluster's storage layer for S3-compatible object access.

The transition from bare worker to storage node requires no data migration — the node starts clean every boot, and SeaweedFS replication handles durability across the cluster.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image at startup. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. "S3-compatible" means any system that speaks the same API. |
| **SSH** | Secure Shell — a protocol for encrypted remote login to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`). |
| **Drift** | The gap between what the operator *intends* (defined state) and what the machine *actually does* (detected state). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed file system and object store designed for massive scale, with S3-compatible APIs. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Services are defined as `.service` unit files. |
| **Telemetry** | Automated collection of data from systems — in this lab, node status, running services, and loaded models. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:34 AM EST.*
