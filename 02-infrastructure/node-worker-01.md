# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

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

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime.

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly into the manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

The node is **not yet registered** (`registered: false`), meaning it has not completed onboarding into the cluster's discovery and telemetry pipeline.

### Endpoint

Network access is templated through the same inventory mechanism:

| Field | Template |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role of `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` drives drift reporting.

### Services

No services are defined, detected, or planned in the current manifest. This is consistent with a diskless worker that accepts workloads on demand rather than running persistent daemons.

---

## Deployment & Wiring

### Telemetry & Topology

The telemetry pipeline (`lab-runner/telemetry_payload.py`) reads `inventory.json` and builds a topology map. For each node, it merges metadata including `role_badge`, `purpose`, and `expected_services`. The default payload for a worker-class node is:

```python
default(host, {
    "role_badge": "WORKER",
    "purpose": "Cluster node.",
    "expected_services": []
})
```

Because `worker-01` has no defined services, its `expected_services` list remains empty. The telemetry collector will flag it as unreachable if live probing fails, which is the current state.

### Drift Resolution

Drift is present because the node is defined as `active` but detected as `unreachable`. To resolve:

1. **Verify network connectivity** — confirm the node has a valid DHCP lease or static IP matching `${INVENTORY.worker-01.ip}`.
2. **Complete registration** — set `registered: true` in `profile_infra.yaml` once the node is reachable and onboarded.
3. **Re-run discovery** — the next telemetry cycle should populate `roles.detected` and `services.detected` if the node responds.

### Planned Expansion: SeaweedFS

When the `seaweedfs-volume` future role is activated, expect new entries under `services.defined` with a SeaweedFS volume server unit and port. This would transform `worker-01` from a passive compute resource into an active participant in the cluster's distributed storage layer.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local OS or disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) identifying a specific host. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a de facto standard for compatible storage systems. |
| **Drift** | A mismatch between the operator-defined desired state and the machine-observed actual state, flagged by discovery tooling. |
| **Diskless** | A node that boots and operates entirely from RAM and network resources, with no persistent local storage. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed object storage system with an S3-compatible API. |
| **Telemetry** | Automated collection of runtime metrics and status data from cluster nodes for monitoring and drift detection. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **RAM** | Random Access Memory — volatile, high-speed memory used for running workloads; cleared on reboot. |
| **DHCP** | Dynamic Host Configuration Protocol — the network protocol that automatically assigns IP addresses to devices joining a network. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:26 AM EST.*
