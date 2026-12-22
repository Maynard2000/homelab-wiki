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

Hardware specs are templated via inventory variables, meaning the node's physical details are resolved at deploy time from `inventory.json`:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

This templating approach keeps `profile_infra.yaml` hardware-agnostic. Whatever board or mini-PC is assigned to the worker-01 slot, the profile remains valid — only the inventory values change.

### Endpoint

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The endpoint block follows the same pattern as every other node in the cluster (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`), ensuring uniform discovery and SSH access.

### Services

```yaml
services:
  defined: []
  detected: []
  future: []
```

No services are declared, detected, or planned at the service level. The `future` role `seaweedfs-volume` suggests that when SeaweedFS is deployed, it will appear here as a named service with a port and systemd unit — mirroring how `agx-orin` declares `qdrant` (port `6333`), `raphael-rag` (port `8002`), and `llama-server` (port `8080`).

### Role Lifecycle

| Stage | Roles |
|---|---|
| Defined (intent) | diskless-alpine-worker |
| Detected (reality) | diskless-alpine-worker |
| Future (planned) | seaweedfs-volume |

The `state_semantics` block in `profile_infra.yaml` governs how these stages interact:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

Because `defined` and `detected` match, drift is `none`. The `future` role is correctly excluded from drift math, so adding `seaweedfs-volume` to the plan won't trigger false-positive alerts.

---

## Deployment & Wiring

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) processes worker-01 through `build_topology_json()`, which reads `inventory.json`, merges metadata, and collects live telemetry. For worker-01, the default metadata path applies:

```python
default(host, {
    "role_badge": "WORKER",
    "purpose": "Cluster node.",
    "expected_services": []
})
```

Since `services.defined` is empty, the `expected_services` list remains empty — no systemd units are tracked for this node. When services are eventually declared (e.g., a `seaweedfs-volume.service`), the pipeline will automatically pick them up by iterating over `services.defined` entries and extracting `unit` or `name` fields.

### Network Boot & Diskless Operation

As a diskless Alpine node, worker-01 relies on:

1. **[PXE](/glossary#pxe) boot** — the node fetches its kernel and [initramfs](/glossary#initramfs) over the network at power-on.
2. **RAM-based root filesystem** — Alpine's `modloop` or a similar mechanism loads the OS into tmpfs.
3. **Remote storage** — any persistent data (logs, scratch, [SeaweedFS](/glossary#seaweedfs) volumes) must be mounted via [NFS](/glossary#nfs), iSCSI, or similar remote protocols.

No `init` or `docker` values are hardcoded; they resolve from inventory, meaning the node could run either systemd or OpenRC depending on the Alpine image variant chosen.

### Planned: SeaweedFS Volume

The `future` role `seaweedfs-volume` signals the next deployment step. When activated, the expected pattern (based on cluster conventions) would be:

```yaml
services:
  future:
  - name: seaweedfs-volume
    port: '<assigned-port>'
    unit: seaweedfs-volume.service
    state: enabled
```

This would follow the same declaration pattern used by `agx-orin`'s services, where each entry specifies `name`, `port`, `unit`, and `state`. The telemetry pipeline would then track it alongside other cluster services.

### Drift Monitoring

Worker-01's drift status is computed by comparing `status.defined` against `status.detected`. Both are `active`, yielding `drift: none`. The `loaded_models` array is empty, consistent with a node that runs no inference workloads. If a model were loaded (as on `agx-orin` with `:8080 -> Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`), it would appear here.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. SeaweedFS provides an S3-compatible layer. |
| **SSH** | Secure Shell — the encrypted protocol used to remotely access and manage the node. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname (e.g., `worker-01.lab.local`), not just the short name. |
| **Drift** | The difference between what the operator *intends* (defined) and what the machine *actually runs* (detected). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed file system that provides S3-compatible object storage, HDFS-like volume management,

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:47 PM EST.*
