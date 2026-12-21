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

Because the node is diskless, hardware details are resolved at boot time from the inventory JSON rather than being hardcoded. This keeps `profile_infra.yaml` portable across hardware swaps — replace the physical box, update the inventory entry, and the profile reflects the change without editing the node definition.

### Endpoint

| Field | Template Reference |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three endpoint fields are inventory-driven, meaning the node's network identity is managed centrally. This is critical for a diskless node: if the IP or hostname changes, only the inventory JSON needs updating — no on-device configuration to chase.

### Services

The services arrays are empty across all three states:

- **Defined:** `[]` — no services are declared in the profile.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no services are planned in the immediate roadmap.

This is intentional. Worker-01 is a raw compute slot. When workloads are assigned, they will appear first in the `future` array, then be promoted to `defined` with explicit `name`, `port`, `unit`, and `state` fields — following the same pattern used by `agx-orin` (e.g., `qdrant` on port `6333`, `raphael-rag` on port `8002`, `llama-server` on port `8080`).

### Role Roadmap

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `seaweedfs-volume` future role signals a planned transition. SeaweedFS would turn worker-01 into a distributed object-storage node, providing S3-compatible storage across the cluster. This is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml` — only `defined` vs. `detected` is compared for drift.

---

## Deployment & Wiring

### Inventory Registration

Worker-01 is registered (`registered: true`) in the cluster inventory. The inventory source file lives at `~/homelab-iac/inventory.json`, and the IaC repo is at `~/homelab-iac`. The inventory snapshot timestamp (`2026-12-03T13:50:21Z`) reflects the last time the full cluster state was captured.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) processes worker-01 through its `_merged_meta()` function. Since worker-01 has no explicitly defined services, the telemetry collector falls back to the default metadata:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

This means worker-01 appears in topology reports as a generic `WORKER` with no expected services — accurate but unremarkable. If services are added to the profile, the telemetry script will iterate over `services.defined`, extract `unit` and `name` fields, and build the `expected_services` list automatically.

### Drift Monitoring

The `build_topology_json()` function reads the inventory JSON, merges metadata, and optionally collects live telemetry. For worker-01, drift is `none` because:

- `status.defined` = `active`
- `status.detected` = `active`

These match. The discovery pipeline confirms the node is reachable and its role badge (`diskless-alpine-worker`) matches the operator-authored intent exactly.

### Bringing Up Services (Future)

When worker-01 is assigned workloads, follow the **Service Bringup SOP** (`homelab-iac/docs/runbooks/service-bringup-sop.md`). The general pattern from existing nodes:

1. Add the service to `services.defined` in `profile_infra.yaml` with `name`, `port`, `unit`, and `state: enabled`.
2. Deploy the [systemd unit](/glossary#systemd-unit) on the node.
3. Verify discovery detects the service in `services.detected` with `state: running`.
4. Confirm drift remains `none`.

No ports, systemd units, or [Ansible](/glossary#ansible) playbooks are currently wired for worker-01 — it is a clean slate awaiting assignment.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. Essential for diskless nodes like worker-01. |
| **RAM** | Random Access Memory — volatile memory. A diskless node runs entirely from RAM; all state is lost on reboot. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. SeaweedFS provides an S3-compatible layer. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files (like `profile_infra.yaml`) instead of manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain (e.g., `worker-01.lab.local`). |
| **Drift** | The difference between what the operator *intends* (`defined`) and what the machine *actually is* (`detected`). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files, with an S3-compatible API. |
| **SOP** | Standard Operating Procedure — a documented step-by-step process for completing a task consistently. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:58 PM EST.*
