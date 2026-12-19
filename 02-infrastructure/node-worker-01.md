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

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime.

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hard-coding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current requirement.

### Services

No services are defined, detected, or planned in the current manifest:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This is consistent with the diskless-worker pattern — the node is a blank-slate compute target. Services will be added here as workloads are assigned.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery or orchestration layer. Until registration is complete, the node will remain in `unreachable` status from the telemetry collector's perspective.

### Telemetry & Drift Detection

The lab-runner telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and service state. For `worker-01`, the default payload assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

The telemetry collector merges `defined` services from `profile_infra.yaml` into the expected-services list. Since `worker-01` has zero defined services, the expected list remains empty. When the node becomes reachable, the collector will compare detected state against this baseline and report drift accordingly.

### Bringing the Node Online

To resolve the current drift and bring `worker-01` into alignment:

1. **Network boot** — Ensure PXE/DHCP infrastructure is serving the Alpine diskless image to the node's MAC address.
2. **Inventory registration** — Set `registered: true` in `profile_infra.yaml` once the node is operational.
3. **SSH reachability** — Verify the SSH port defined in `inventory.json` is open and the node responds to discovery probes.
4. **Role assignment** — Once reachable, the detected role should populate as `diskless-alpine-worker`, clearing drift.
5. **Service deployment** — As workloads are assigned, add service entries under `services.defined` with `name`, `port`, `unit`, and `state` fields, following the same pattern used on `agx-orin` (e.g., `qdrant.service`, `raphael-rag.service`).

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, the node will need:

- A `seaweedfs` service entry with the appropriate port and systemd unit.
- Network-attached or RAM-backed storage paths for volume data.
- Integration with the cluster's S3-compatible API layer.

This remains a planned expansion and is not yet reflected in any active configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage systems. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote terminal access. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.lab.local`). |
| **Drift** | The divergence between *defined* (intended) state and *detected* (actual) state. Drift signals misconfiguration or unreachable nodes. |
| **Diskless** | A compute model where the OS is loaded over the network into RAM; no local storage is used for the operating system. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage with horizontal scalability. |
| **Telemetry** | Automated collection of runtime metrics and state data from cluster nodes for monitoring and drift detection. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through declarative, machine-readable configuration files. |
| **Systemd unit** | A service definition file used by the systemd init system to manage processes (start, stop, restart, enable at boot). |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:16 PM EST.*
