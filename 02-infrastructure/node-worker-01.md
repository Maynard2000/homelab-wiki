# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data migration concerns.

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

Defined and detected states are in full alignment — no drift.

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments.

| Property | Source |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field likely references a minimal Alpine Linux image loaded into RAM via network boot. The init system is whatever Alpine ships with by default (typically OpenRC). Docker availability is templated, suggesting container support is optional and may be enabled on demand.

### Endpoint & Networking

The node's network identity is fully templated:

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

This means the actual IP, SSH port, and fully-qualified domain name are resolved from `inventory.json` at render time. The node is registered (`registered: true`) and reachable via SSH on the configured port.

### Services

The node has **zero services** in all three states:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — no services observed running.
- **Future:** `[]` — no planned services yet.

This is consistent with its role as a bare compute worker. Unlike `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server`), `worker-01` is a blank slate.

### Role Roadmap

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `seaweedfs-volume` future role signals a planned transition. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster. This would require updating `profile_infra.yaml` with service definitions (SeaweedFS volume server unit, port, and state) and ensuring the node has sufficient RAM and network throughput for I/O-intensive workloads.

## Deployment & Wiring

### Inventory Integration

`worker-01` is defined in `profile_infra.yaml` under the `nodes:` key. All hardware and endpoint values use `${INVENTORY.worker-01.*}` variable references, which are resolved from `~/homelab-iac/inventory.json`. This pattern is shared across all cluster nodes and ensures a single source of truth for hardware details.

The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) in `profile_infra.yaml` indicates when the inventory was last captured. Any changes to `worker-01`'s hardware or network config must be reflected in `inventory.json` and then re-rendered into the profile.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and service state. For `worker-01`, the default payload assigns:

- `role_badge`: `"WORKER"`
- `purpose`: `"Cluster node."`
- `expected_services`: `[]`

The telemetry collector merges defined services from `profile_infra.yaml` into the expected services list. Since `worker-01` has no defined services, the expected list remains empty. When the node's status is polled, the discovery process compares defined vs. detected state to compute drift. Currently, drift is `none`.

### State Semantics

Per `profile_infra.yaml`, the cluster uses three-state semantics:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `worker-01`, all three states are `active`, and drift is `none`. The `future` state for the `seaweedfs-volume` role is tracked but does not affect current drift calculations.

### No Ports, No systemd Units

Because the node runs no services, there are no ports to wire, no systemd (or OpenRC) units to manage, and no Ansible playbooks targeting it for service deployment. Any future deployment — such as the planned SeaweedFS volume server — would require:

1. Adding service definitions to `profile_infra.yaml` under `worker-01.services.defined`.
2. Creating or referencing an Ansible playbook to install and configure the service.
3. Updating `inventory.json` if new ports or endpoints are needed.
4. Re-rendering the profile and running discovery to confirm detected state matches defined state.

### Drift Monitoring

The cluster's drift detection compares `services.defined` against `services.detected` for each node. For `worker-01`, both are empty, so drift is trivially `none`. If a service were to appear on the node without being defined in the profile, it would be flagged as drift — an unexpected service running on a node that should be bare.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including both the hostname and the domain (e.g., `worker-01.homelab.local`). |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard. SeaweedFS provides an S3-compatible interface for self-hosted object storage. |
| **Drift** | The difference between what the operator *intends* (defined state) and what the machine *actually shows* (detected state). Zero drift means perfect alignment. |
| **RAM disk** | A portion of RAM treated as a block device. Diskless nodes run entirely from RAM, so all data is lost on reboot. |
| **OpenRC**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:02 PM EST.*
