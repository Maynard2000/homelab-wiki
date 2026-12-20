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

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's current bare state.

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at deploy time from `inventory.json`. This is standard practice for diskless nodes whose hardware may change between reboots or PXE sessions.

| Property | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is also templated:

| Property | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Phase | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` drives drift reporting.

### Services

No services are defined, detected, or planned in the current YAML. The telemetry pipeline's `build_topology_json()` function iterates `services.defined` to build an `expected_services` list — for worker-01 this yields an empty list, so the node contributes no service-level telemetry.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it is not yet discoverable by the homelab's discovery pipeline, which explains the `unreachable` detected status and the resulting drift.

### Bringing the Node Online

To resolve drift and make worker-01 a first-class cluster member:

1. **Set `registered: true`** in `profile_infra.yaml` once the node is physically racked and network-booted.
2. **Populate `inventory.json`** with the node's actual IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
3. **Verify PXE boot** — the node must successfully fetch its Alpine Linux root filesystem over the network and reach a login shell.
4. **Confirm discovery** — run the telemetry pipeline (`lab-runner/telemetry_payload.py`) with `live=True` to confirm the node reports in `collect_telemetry()` output.

### Planned Service: SeaweedFS Volume

When the `seaweedfs-volume` future role is activated, you will need to:

- Add a service entry under `services.defined` with the SeaweedFS volume server unit name and port.
- Ensure the node has sufficient RAM for the volume server's in-memory index.
- Configure remote storage backends (the node has no local disk).

### Drift Remediation Checklist

| Step | Action |
|---|---|
| 1 | Rack node, connect to management network |
| 2 | PXE boot into Alpine Linux |
| 3 | Update `inventory.json` with real specs |
| 4 | Set `registered: true` in `profile_infra.yaml` |
| 5 | Run telemetry pipeline, confirm detection |
| 6 | Verify drift clears (defined == detected) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. The node downloads its OS image over the network. |
| **RAM** | Random Access Memory — volatile memory. A diskless node runs entirely from RAM; all state is lost on reboot. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain suffix. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a de facto standard. SeaweedFS provides an S3-compatible layer. |
| **Drift** | The divergence between `defined` (operator intent) and `detected` (machine reality). Drift signals that a node's actual state doesn't match what the operator expects. |
| **Telemetry** | Automated collection of runtime data from nodes — here, the `lab-runner/telemetry_payload.py` script gathers status, services, and loaded models. |
| **SeaweedFS** | An open-source distributed storage system designed for large-scale small files, offering S3-compatible object storage with horizontal scalability. |
| **Init** | The initialization system (e.g., systemd, OpenRC) that starts and manages services at boot. Alpine Linux typically uses OpenRC. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable configuration files rather than manual processes. Here, `profile_infra.yaml` serves as the IaC source of truth. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:48 PM EST.*
