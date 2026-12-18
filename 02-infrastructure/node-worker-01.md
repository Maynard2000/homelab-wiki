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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs or hardware details into the declarative manifest.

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

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current obligation.

### Services

No services are currently defined, detected, or planned in the `services` block. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will pick up any services added here — it iterates `services.defined`, extracts unit names or service names, and appends them to the node's `expected_services` list for monitoring.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management plane. Until registration is complete, the node will remain in `unreachable` status from the telemetry collector's perspective.

### Bringing the Node Online

Based on the cluster's standard workflow:

1. **Network boot** — Configure PXE/DHCP to serve the Alpine diskless image to `worker-01`'s MAC address.
2. **Inventory entry** — Add the node's real IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker version to `~/homelab-iac/inventory.json`.
3. **Profile render** — The templated variables (`${INVENTORY.worker-01.*}`) resolve at render time, populating `profile_infra.yaml` with concrete values.
4. **Registration** — Set `registered: true` once the node is reachable and verified.
5. **Service assignment** — Add any services (e.g., SeaweedFS volume server) to the `services.defined` block with name, port, unit, and state.

### Drift Resolution

Drift is currently `present` because the defined state says `active` but the detected state says `unreachable`. Once the node is powered on, network-booted, and reachable by discovery, the detected status should flip to `active` and drift will clear to `none` — matching the pattern seen on healthy nodes like `maynard-Z170N-Gaming-5`.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects telemetry from all nodes in `inventory.json`. For `worker-01`, it will report:

- **Role badge**: `WORKER` (default fallback)
- **Purpose**: `Cluster node.`
- **Expected services**: empty list (no services defined)

Once services are added to the YAML, the telemetry pipeline will automatically include them in monitoring without code changes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.homelab.local`). |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object stores like SeaweedFS. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files rather than manual configuration. |
| **Drift** | The divergence between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). |
| **SeaweedFS** | An open-source distributed object storage system providing S3-compatible APIs with horizontal scalability. |
| **RAM disk** | A block of RAM treated as a block device — used by diskless nodes as ephemeral root filesystem. |
| **Telemetry** | Automated collection of metrics and status data from nodes for monitoring and drift detection. |
| **State semantics** | The convention in `profile_infra.yaml` distinguishing `defined` (authoritative intent), `detected` (observed reality), and `future` (planned work, excluded from drift). |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:47 PM EST.*
