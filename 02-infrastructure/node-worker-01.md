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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the manifest.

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

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current obligation.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will pick up any services added to the `defined` block and include them in the expected-services list for monitoring.

## Deployment & Wiring

### Registration Status

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been onboarded into the active discovery and management loop. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reporting.

### Drift Resolution

Drift is present because the defined state says `active` but the detected state says `unreachable`. To resolve:

1. **Verify network boot** — confirm PXE/DHCP is serving the Alpine image to the node's MAC address.
2. **Check inventory.json** — ensure `worker-01` has a valid IP, SSH port, and FQDN entry.
3. **Set `registered: true`** in `profile_infra.yaml` once the node is reachable and stable.
4. **Re-run discovery** — the telemetry collector should then report the node as `active` and detect the `diskless-alpine-worker` role.

### Telemetry Integration

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json`, merges node metadata, and collects live telemetry. Once `worker-01` is reachable, it will appear in the topology output with its role badge (`WORKER` by default) and expected services list.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, expect:

- A SeaweedFS volume server process running on the node
- New service entries in the `defined` block (port, unit, state)
- S3-compatible object storage endpoints exposed to the cluster
- Potential integration with backup or media pipelines

This would transform `worker-01` from a stateless compute node into a distributed storage contributor, though its diskless nature means data would still be ephemeral unless backed by an external volume or replication factor.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local OS or disk. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (observed) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `worker-01.lab.local`). |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object stores. |
| **SeaweedFS** | An open-source distributed object storage system designed for high performance and small-file optimization. |
| **RAM disk** | A portion of RAM treated as block storage — fast but volatile; data is lost on reboot. |
| **Diskless** | A node with no local boot disk; the OS is loaded over the network and runs in memory. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **TLA** | Three-Letter Acronym — a concise abbreviation like PXE or S3. |
| **State semantics** | The rules governing how `defined`, `detected`, and `future` states interact (e.g., `future` is excluded from drift). |
| **Telemetry** | Automated collection of runtime data (status, services, models) from cluster nodes for monitoring and reporting. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:48 AM EST.*
