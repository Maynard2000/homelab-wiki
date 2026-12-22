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

Because the node is diskless, hardware details are resolved at boot time from the inventory file rather than being hardcoded in the profile. This keeps `profile_infra.yaml` portable across hardware swaps — replace the physical box, update the inventory entry, and the profile remains valid.

### Endpoint

| Field | Template Reference |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All endpoint values are resolved from `inventory.json` at profile-load time. This means the node's IP, SSH port, and fully-qualified domain name are managed centrally and never duplicated in the IaC profile.

### Services

The services arrays are explicitly empty across all three states:

- **Defined:** `[]` — no services are declared in the operator-authored intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no services are planned in the immediate roadmap.

This is a deliberate design choice. Worker-01 is a **compute slot**, not a service host. When workloads are assigned, they will be deployed as ephemeral containers or processes that leave no trace after shutdown.

### Role Lifecycle

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When the operator is ready to activate it, the role will be promoted to `defined`, the corresponding SeaweedFS volume service will be added to the services block, and drift detection will begin monitoring alignment.

---

## Deployment & Wiring

### Registration

Worker-01 is registered (`registered: true`) in the cluster inventory. Registration means:

1. The node appears in `inventory.json` and is picked up by `profile_infra.yaml`.
2. The telemetry pipeline (`lab-runner/telemetry_payload.py`) includes it in topology JSON output via `build_topology_json()`.
3. Discovery probes can reach it over [SSH](/glossary#ssh) using the templated endpoint credentials.

### Telemetry Integration

The telemetry collector reads `inventory.json`, iterates over all registered nodes, and merges metadata from `_merged_meta()`. For worker-01, since no explicit metadata overrides exist, the default fallback applies:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

This ensures worker-01 appears in topology dashboards with a `WORKER` badge even before richer metadata is authored. The `expected_services` list is built by scanning `services.defined` entries — since worker-01's list is empty, no service expectations are generated, and no false-positive alerts will fire.

### Drift Detection

Drift is computed by comparing `defined` vs. `detected` states. For worker-01:

- **Roles:** defined matches detected → no drift.
- **Services:** both empty → no drift.
- **Status:** both `active` → no drift.

The `drift: none` status confirms the node is operating exactly as declared. Any future service additions or role changes will be caught by the next discovery cycle if they diverge from the profile.

### Path to seaweedfs-volume Activation

When the operator decides to activate the planned `seaweedfs-volume` role, the workflow would be:

1. Add the role to `roles.defined` in `profile_infra.yaml`.
2. Define the SeaweedFS volume service (name, port, unit, state) under `services.defined`.
3. Deploy the [SeaweedFS](/glossary#seaweedfs) volume server on the node (via [Ansible](/glossary#ansible) playbook or manual bringup per the Service Bringup [SOP](/glossary#sop)).
4. Verify discovery detects the new service and role, confirming zero drift.

Until that step is taken, worker-01 remains a clean, idle compute resource — available for ad-hoc workloads but not committed to any persistent function.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means any system that speaks the same HTTP API for storing and retrieving objects. |
| **IaC** | Infrastructure as Code — the practice of declaring server configs, roles, and services in version-controlled files (like YAML) rather than configuring machines by hand. |
| **Drift** | The difference between what the operator *declared* a machine should look like (`defined`) and what it *actually* looks like (`detected`). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a machine, e.g., `worker-01.lab.internal`, as opposed to a bare hostname. |
| **SeaweedFS** | An open-source distributed file system designed for small files at scale. It provides an S3-compatible object store and is planned as a future role for this node. |
| **Telemetry** | Automated collection of runtime data (status, services, loaded models) from cluster nodes, used for dashboards and drift detection. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Popular for containers and diskless setups due to its tiny footprint (~5 MB base). |
| **Diskless** |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:50 AM EST.*
