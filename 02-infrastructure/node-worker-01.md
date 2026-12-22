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

Hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`) using variable interpolation:

| Spec | Value (template ref) |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved at boot time from the inventory JSON rather than hardcoded in the profile. This keeps `profile_infra.yaml` portable across different physical machines that may serve as the worker.

### Endpoint

| Field | Template Reference |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three are resolved from `inventory.json` at profile-render time. The node is marked `registered: true`, meaning discovery and telemetry pipelines will include it in topology exports.

### Services

The services block is intentionally empty across all three states:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no planned services yet (the `seaweedfs-volume` role is listed under `roles.future`, not `services.future`).

This is a clean-slate node. When services are eventually assigned, they will follow the same schema used by other cluster nodes — a `name`, `port`, `unit` (systemd unit file), and `state` (`enabled` or `on-demand`).

### Role Roadmap

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `seaweedfs-volume` future role signals a planned transition from a generic compute worker to a **distributed storage node** running SeaweedFS. When activated, this would involve:

- A `seaweedfs` systemd unit (volume server or filer).
- Persistent or replicated storage targets (possibly [NFS](/glossary#nfs) or iSCSI mounts, since the node itself is diskless).
- New port bindings for the [SeaweedFS](/glossary#seaweedfs) master/volume/filer APIs.

Until then, the node remains a passive resource.

---

## Deployment & Wiring

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) processes worker-01 through the standard `build_topology_json()` flow:

1. **Inventory load** — reads `inventory.json` for node metadata.
2. **Service enumeration** — iterates `services.defined`, extracting `unit` and `name` fields. For worker-01, this loop produces an empty `expected_services` list.
3. **Default metadata** — since no explicit metadata overrides exist, the node receives the default badge `WORKER` and purpose `"Cluster node."`

This means worker-01 appears in topology dashboards and drift reports but carries no service-level health checks.

### Drift Detection

The `state_semantics` block in `profile_infra.yaml` defines the drift model:

- **Defined** = operator-authored intent (authoritative).
- **Detected** = machine-observed reality (read-only, refreshed by discovery).
- **Future** = planned work (excluded from drift calculations).

For worker-01, `defined` and `detected` both report `active` with role `diskless-alpine-worker`. Drift is `none`. The `future` role `seaweedfs-volume` is excluded from drift comparison, so its absence in the running state does not trigger alerts.

### Network Boot & Diskless Operation

As a diskless Alpine node, worker-01's deployment relies on:

- **[PXE](/glossary#pxe) boot** — network bootstrapping to load the Alpine kernel and [initramfs](/glossary#initramfs) into [RAM](/glossary#ram).
- **No local persistence** — all state is ephemeral. Any configuration changes are lost on reboot.
- **Remote configuration** — persistent settings (if any) would be fetched from a config server or embedded in the boot image.

No systemd units, Ansible playbooks, or port mappings are currently defined for this node. When the `seaweedfs-volume` role is activated, deployment will require:

1. A [systemd](/glossary#systemd) unit file for the SeaweedFS volume server.
2. Port bindings in `profile_infra.yaml` under `services.defined`.
3. Network firewall rules to expose storage ports to cluster peers.
4. A boot-time mount or network storage target for SeaweedFS data.

### Comparison with Cluster Peers

| Node | Role | Services | Drift |
|---|---|---|---|
| `agx-orin` | edge-ai-worker | 3 (qdrant, raphael-rag, llama-server) | none |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | 1 (llama-server) | none |
| `worker-01` | diskless-alpine-worker | 0 | none |

Worker-01 is the only node in the cluster with zero services. It is fully healthy but idle — a ready resource awaiting workload assignment.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing and retrieving objects. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | The difference between what the operator *wants* a machine to look like (defined) and what it *actually* looks like (detected). Zero

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:12 AM EST.*
