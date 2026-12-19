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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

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
| **Defined** | `diskless-alpine-worker` |
| **Detected** | *(none — node unreachable)* |
| **Future** | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current requirement.

### Services

No services are defined, detected, or planned at this time. The node is intentionally bare — a clean slate for workload assignment.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Until registration is complete, the telemetry collector (`lab-runner/telemetry_payload.py`) will not receive heartbeat data from this node, and the topology JSON will reflect it as absent or stale.

### Drift Resolution

Drift is currently **present** because the defined state says `active` but the detected state says `unreachable`. To resolve:

1. **Verify network boot** — confirm PXE/DHCP is serving the correct Alpine image to the node's MAC address.
2. **Check inventory.json** — ensure `worker-01` has a valid IP, SSH port, and FQDN entry.
3. **Run discovery** — trigger the telemetry collector with `live=True` to re-probe the node.
4. **Confirm SSH reachability** — once booted, validate that `ssh_port` is open and the host key is accepted.

### Telemetry Integration

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json`, merges node metadata, and optionally collects live telemetry. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty — no services to monitor)

Once the node is reachable and registered, the telemetry pipeline will begin reporting its status, and the drift flag should clear automatically on the next discovery cycle.

### Planned Expansion: SeaweedFS

When the `seaweedfs-volume` future role is activated, the node will need:

- A SeaweedFS volume server process (systemd unit or container)
- Network exposure for S3-compatible API endpoints
- Integration with the cluster's distributed storage topology

This is not yet implemented. The `future` role serves as a placeholder in the declarative manifest to track intent without affecting current drift calculations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local OS or disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry-standard protocol for distributed object storage. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (observed) state of a node. |
| **State semantics** | The convention used in `profile_infra.yaml`: `defined` = operator intent (authoritative), `detected` = machine-observed reality (read-only), `future` = planned work (excluded from drift). |
| **Telemetry** | Automated collection of runtime data (status, services, models) from cluster nodes for monitoring and topology mapping. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage, HDFS-like file systems, and disk optimization. |
| **Diskless** | A node that boots and runs entirely from network-served images and RAM, with no persistent local storage. |
| **Init system** | The first process started at boot (PID 1) that manages all other processes — e.g., OpenRC on Alpine, systemd on most Linux distros. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:37 PM EST.*
