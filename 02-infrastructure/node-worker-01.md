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

Hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`) via variable interpolation:

| Spec | Value (template ref) |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved at boot time from the inventory file rather than being hardcoded. The `profile_infra.yaml` schema (version `1.0`) pulls these values at profile-render time, keeping the node definition portable across hardware swaps.

### Endpoint

| Field | Template Reference |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three endpoint fields are inventory-driven, meaning the node's network identity is managed centrally. This is essential for a diskless node — if the node's IP changes, updating the inventory propagates the change across all tooling without touching the node itself.

### Roles

| State | Role(s) |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | `diskless-alpine-worker` |
| Future | `seaweedfs-volume` |

The defined and detected roles match perfectly. The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml` — future roles represent planned work only.

### Services

The services arrays are empty across all three states:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no planned services yet (the `seaweedfs-volume` role is listed under roles, not services).

This is expected for a bare worker node. When services are eventually assigned, they will follow the same pattern used on other cluster nodes (e.g., `agx-orin` defines `qdrant`, `raphael-rag`, and `llama-server` with explicit ports, units, and states).

---

## Deployment & Wiring

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) processes worker-01 through the `build_topology_json()` function. Since the node has no defined services, the `_merged_meta()` function falls through to the default path:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

This means worker-01 appears in the topology JSON with a generic `WORKER` badge and an empty `expected_services` list. The telemetry collector (`collect_telemetry()`) will still probe the node for reachability and status, which is how the `detected: active` state is confirmed.

### Inventory & IaC

Worker-01 is registered (`registered: true`) in the cluster inventory. Its configuration lives in `profile_infra.yaml` under the `nodes` block, sourced from `~/homelab-iac/inventory.json`. The inventory snapshot date is `2026-12-03T13:50:21Z`, and the IaC repo path is `~/homelab-iac`.

To modify worker-01's configuration:

1. Update the relevant `${INVENTORY.worker-01.*}` variables in `inventory.json`.
2. Re-render `profile_infra.yaml` to propagate changes.
3. The next discovery cycle will pick up any role or service changes.

### Ports & systemd

No ports are currently defined or detected. No systemd units are configured. When the node transitions to its `seaweedfs-volume` future role, service definitions will need to be added to the `services.defined` array following the established pattern:

```yaml
services:
  defined:
  - name: seaweedfs-volume
    port: '<port>'
    unit: seaweedfs-volume.service
    state: enabled
```

### Drift Monitoring

The `state_semantics` block in `profile_infra.yaml` defines the drift model:

- **Defined** = operator-authored intent (authoritative).
- **Detected** = machine-observed reality (read-only, refreshed by discovery).
- **Future** = planned work (excluded from drift calculations).

Worker-01 currently shows `drift: none`, meaning the discovery process has confirmed that the node's runtime state matches the operator's intent exactly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from the network instead of a local disk. Essential for diskless nodes like worker-01. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard. SeaweedFS provides an S3-compatible layer. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. The homelab uses `profile_infra.yaml` for this. |
| **Drift** | The difference between what the operator intends (`defined`) and what the machine is actually doing (`detected`). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **systemd** | The init system and service manager used by most modern Linux distributions. Service units (`.service` files) are managed by systemd. |
| **SeaweedFS** | An open-source distributed storage system designed for handling large amounts of data with many small files. Provides S3-compatible object storage. |
| **RAM disk** | A portion of RAM treated as a block device. Diskless nodes run their entire OS from RAM, making all storage ephemeral. |
| **Telemetry** | Automated collection and

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:14 AM EST.*
