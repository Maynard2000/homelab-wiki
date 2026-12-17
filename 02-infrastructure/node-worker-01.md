# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

The node is **not yet registered** (`registered: false`), meaning it has not completed the onboarding handshake with the cluster's discovery and telemetry pipeline.

### Endpoint

| Field | Template |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` states are compared.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When services are added, they will follow the standard structure used across the cluster:

```yaml
services:
  defined:
  - name: <service-name>
    port: '<port>'
    unit: <service>.service
    state: enabled
```

---

## Deployment & Wiring

### Telemetry & Discovery

The `lab-runner/telemetry_payload.py` script collects node metadata and telemetry. For `worker-01`, the default payload assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty)

The telemetry collector merges `inventory.json` node entries with live probe data. Because `worker-01` is currently unreachable, no live telemetry is returned, and the detected state remains empty.

### Bringing the Node Online

To resolve the drift and register the node:

1. **Network boot** — Ensure PXE/DHCP is configured so the node can boot Alpine Linux into RAM.
2. **Inventory entry** — Populate `~/homelab-iac/inventory.json` with the node's IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
3. **Set `registered: true`** — Flip the registration flag in `profile_infra.yaml` once the node is reachable.
4. **Discovery run** — Execute the telemetry collector (`telemetry_payload.py`) with `live=True` to probe the node and populate `detected` states.
5. **Drift check** — Compare `defined` vs. `detected` roles and services. Drift should clear once the node responds.

### Service Bringup

When the node is ready to accept services (e.g., the planned `seaweedfs-volume` role), follow the **Service Bringup Standard Operating Procedure** (`homelab-iac/docs/runbooks/service-bringup-sop.md`). This SOP covers unit file creation, systemd enablement, port registration, and verification.

### Ports

No ports are currently assigned. Future service ports will be declared in the `services.defined` block and templated via `${INVENTORY.worker-01.services.<name>.port}` if dynamic assignment is needed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network instead of a local disk. |
| **SOP** | Standard Operating Procedure — a documented step-by-step process for performing a task consistently. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a compatibility standard for self-hosted storage like SeaweedFS. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`). |
| **Drift** | A mismatch between the operator-defined desired state and the machine-observed actual state. |
| **Diskless** | A node that boots and runs without a local storage device, relying on network boot and RAM. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with an S3-compatible API. |
| **Telemetry** | Automated collection of runtime data (status, services, metrics) from nodes for monitoring and drift detection. |
| **RAM** | Random Access Memory — volatile memory; all state is lost on reboot, which is intentional for diskless nodes. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable config files rather than manual processes. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:28 PM EST.*
