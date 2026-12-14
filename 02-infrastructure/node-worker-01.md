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
| Status (detected) | unreachable |
| Drift | present |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | *(none)* |

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime.

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs or hardware details into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (runtime) | *(none — unreachable)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current requirement.

### Services

No services are defined, detected, or planned at this time. The empty `services.defined`, `services.detected`, and `services.future` arrays confirm this node is a pure compute resource with no application-layer footprint.

## Deployment & Wiring

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been fully onboarded into the cluster's discovery and telemetry pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which carry `registered: true`.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and service states. For `worker-01`, the default payload assigns:

- `role_badge`: `"WORKER"`
- `purpose`: `"Cluster node."`
- `expected_services`: `[]`

Because the node is unreachable, no live telemetry is collected. The `build_topology_json()` function reads from `inventory.json` and merges metadata, but `worker-01` will appear with empty detected states until it comes online.

### Drift Resolution

Drift is present because `status.defined` is `active` but `status.detected` is `unreachable`. To resolve:

1. **Verify network connectivity** — confirm the node's IP and SSH port from `inventory.json` are correct and the node is powered on.
2. **Check PXE boot** — if diskless, ensure the DHCP/TFTP infrastructure is serving the Alpine image.
3. **Re-run discovery** — once reachable, the discovery process should update `status.detected` to `active` and populate `roles.detected` with `diskless-alpine-worker`.

### Planned Expansion: SeaweedFS

When the `seaweedfs-volume` role is activated, expect:

- A new service entry in `services.defined` with a SeaweedFS volume server unit.
- A port assignment for S3-compatible API access.
- Potential dependency on network-attached storage or peer nodes for replication.

No systemd units, ports, or Ansible playbooks are currently wired for this node. All deployment configuration will be added to `profile_infra.yaml` and `inventory.json` when the role is promoted from `future` to `defined`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific node (e.g., `worker-01.homelab.local`). |
| **Drift** | A mismatch between the operator's defined intent (`status.defined`) and the machine's observed reality (`status.detected`). |
| **Diskless** | A node with no local storage; the OS and all state live in RAM or are fetched remotely at boot. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with an S3-compatible API layer. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled manifests rather than manual configuration. |
| **Telemetry** | Automated collection of runtime metrics and state data from nodes for monitoring and drift detection. |
| **RAM** | Random Access Memory — volatile memory; data is lost on reboot, which is why diskless nodes require stateless workloads. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol often used alongside PXE to deliver boot images to diskless clients. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:22 AM EST.*
