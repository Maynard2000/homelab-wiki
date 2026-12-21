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

Hardware specs are templated through the inventory variable system (`${INVENTORY.worker-01.*}`), meaning the actual values are resolved at deploy time from `~/homelab-iac/inventory.json`. The profile declares fields for:

| Spec Field | Inventory Key |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

This indirection keeps `profile_infra.yaml` portable — the same profile can describe different physical hardware by swapping inventory values.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Services

The node is intentionally service-free:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

No systemd units, no containers, no listening ports. This is by design — worker-01 is a raw compute slot, not a service host.

### Role Roadmap

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, worker-01 will run a SeaweedFS volume server, contributing distributed object storage to the cluster.

---

## Deployment & Wiring

### Registration

The node is registered (`registered: true`) in the cluster inventory. Registration means the discovery pipeline can reach it and report telemetry back to `lab-runner/telemetry_payload.py`.

### Telemetry Integration

The telemetry collector (`build_topology_json`) reads `inventory.json`, merges node metadata, and collects live telemetry. For worker-01, the default metadata path applies:

```python
default(host, {
    "role_badge": "WORKER",
    "purpose": "Cluster node.",
    "expected_services": []
})
```

Since worker-01 defines no services, the `expected_services` list remains empty. The telemetry pipeline will not flag missing services as anomalies.

### Drift Monitoring

Drift is calculated by comparing `defined` vs. `detected` states. For worker-01:

- **Roles:** defined matches detected → no drift
- **Services:** both empty → no drift
- **Status:** both `active` → no drift

The node will only trigger drift alerts if its detected role diverges from `diskless-alpine-worker` or if unexpected services appear at runtime.

### Future Deployment: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the deployment will require:

1. A new service entry in `profile_infra.yaml` under `worker-01.services.defined` with the SeaweedFS volume unit name and port.
2. An init system capable of managing the service (likely OpenRC on Alpine, given the `init` field is templated).
3. Network connectivity to other cluster nodes for replication and S3 [API](/glossary#api) access.

No playbooks or systemd units are currently wired for this node — it is pre-staged and waiting.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means any system that speaks the same HTTP API for storing/retrieving objects. |
| **Drift** | The gap between what the operator *intends* a node to be (defined) and what the node *actually is* (detected). Zero drift = perfect alignment. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files. It provides an S3-compatible API and horizontal scalability. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `worker-01.lab.local`), used for unambiguous network addressing. |
| **Init system** | The first process (PID 1) that starts on boot and manages other services. Common examples: systemd, OpenRC, runit. Alpine Linux typically uses OpenRC. |
| **Telemetry** | Automated collection of runtime data (status, services, models loaded) from nodes, used for monitoring and drift detection. |
| **State semantics** | The three-state model used in this homelab: **defined** (operator intent), **detected** (observed reality), **future** (planned work, excluded from drift). |
| **Diskless** | A node with no local storage for the OS — it boots into RAM and relies on network resources. Reboots reset it to a known-good state. |
| **IaC** | Infrastructure as Code — managing servers through declarative config files (like YAML) rather than manual setup, enabling reproducibility and version control. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:36 PM EST.*
