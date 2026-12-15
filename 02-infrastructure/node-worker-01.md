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
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current requirement.

### Services

No services are defined, detected, or planned in the current manifest. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will pick up any services added to `services.defined` and merge them into the expected-services list for monitoring. The logic iterates over defined service entries, extracts the `unit` or `name` field, and appends it to the node's `expected_services` array — so adding a service to the YAML is sufficient to bring it under telemetry coverage.

## Deployment & Wiring

### Registration Status

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been onboarded into the cluster's discovery and management plane. Contrast this with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which are `registered: true` and actively detected.

### Drift Resolution

Drift is present because the defined state says `active` but the detected state says `unreachable`. The telemetry system (`collect_telemetry()` in `telemetry_payload.py`) reads live node data and compares it against the inventory. Until the node becomes reachable — either by coming online or by being decommissioned from the manifest — drift will persist.

To resolve drift:

1. **If the node should be active**: bring it online, ensure network boot succeeds, and confirm discovery can reach it at the templated IP/port.
2. **If the node is decommissioned**: remove or update its entry in `profile_infra.yaml` and `inventory.json`.

### Network Boot Considerations

As a diskless Alpine node, `worker-01` depends on:

- **PXE/DHCP infrastructure** to deliver the boot image
- **Network connectivity** to reach any remote storage or configuration endpoints
- **RAM sufficiency** to hold the entire OS and workload in memory

No systemd units, Docker containers, or port mappings are currently configured for this node. When services are added (e.g., the future `seaweedfs-volume` role), they will follow the same pattern as other cluster nodes: define the service name, port, unit file, and state in `profile_infra.yaml`, then deploy via the IaC repo at `~/homelab-iac`.

### Telemetry Integration

The telemetry pipeline assigns a default role badge of `WORKER` and purpose of `"Cluster node."` for any node without explicit metadata. Since `worker-01` has no detected services, its telemetry payload will reflect an empty `expected_services` list until services are defined and the node becomes reachable.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object storage. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.homelab.local`). |
| **RAM disk** | A portion of RAM treated as a block device, used here as the root filesystem for a diskless node. |
| **SeaweedFS** | An open-source distributed object store designed for handling large amounts of data with horizontal scalability. |
| **Telemetry** | Automated collection and transmission of node metrics and status data to a central monitoring system. |
| **State semantics** | The convention used in `profile_infra.yaml`: *defined* = operator intent, *detected* = observed reality, *future* = planned work (excluded from drift). |

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:28 AM EST.*
