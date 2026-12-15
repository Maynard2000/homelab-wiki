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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — no hardcoded IPs, RAM sizes, or OS versions in the profile itself.

| Spec | Source Template |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Compare this to `maynard-Z170N-Gaming-5` and `orin-nano`, both of which are `registered: true` and reporting detected roles and services.

### Role Definitions

| Category | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` mismatches trigger drift alerts.

### Services

No services are defined, detected, or planned in the current profile. The telemetry collector (`lab-runner/telemetry_payload.py`) will pick up any services added to the `defined` block and include them in the expected-services list for monitoring. The collector's default metadata for worker-class nodes sets `role_badge: "WORKER"` and `purpose: "Cluster node."` with an empty `expected_services` list — consistent with this node's current state.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The root filesystem is either an NFS mount, an initramfs overlay, or a tmpfs — the specific mechanism is governed by the OS and init values in `inventory.json`. No systemd unit files or Docker containers are declared in the profile, so there are no service-level ports to wire at this time.

### Telemetry & Discovery

The node is currently **unreachable** by the discovery pipeline. Once it comes online and is registered (`registered: true`), the telemetry system will:

1. Probe the endpoint at the templated IP and SSH port.
2. Collect running services and compare against `services.defined`.
3. Report detected roles and populate `roles.detected`.
4. Calculate drift by diffing `defined` vs. `detected` states.

Until registration is complete, the node will continue showing `drift: present` because the defined state says `active` but the detected state says `unreachable`.

### Bringing the Node Online

To resolve drift and activate `worker-01`:

1. **Verify network boot** — confirm PXE/DHCP is serving the correct Alpine image to the node's MAC address.
2. **Set `registered: true`** in `profile_infra.yaml` once the node is reachable.
3. **Populate `inventory.json`** with the actual IP, SSH port, FQDN, hardware model, RAM, OS, init, and Docker values.
4. **Run discovery** — the telemetry pipeline should then detect the node and update `roles.detected` and `services.detected`.
5. **Add services** — when workloads are assigned, add entries under `services.defined` with `name`, `port`, `unit`, and `state` fields, following the same pattern used on `agx-orin` (e.g., `qdrant.service` on port `6333`).

### Future: SeaweedFS Volume Role

When the `seaweedfs-volume` role is activated, expect new service definitions for the SeaweedFS volume server — likely including a port for the volume gRPC/HTTP API and a corresponding systemd unit. This would transform `worker-01` from a bare compute node into a distributed storage participant, complementing the cluster's existing inference and RAG workloads.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `worker-01.homelab.local`), as opposed to a short hostname. |
| **Drift** | The difference between what the operator *intends* (`defined`) and what the machine *actually shows* (`detected`). Drift means the node isn't matching its expected configuration. |
| **Diskless** | A machine with no local boot drive. The entire OS runs in RAM, loaded over the network. Rebooting wipes all state. |
| **SeaweedFS** | An open-source distributed object storage system that provides an S3-compatible API. A `seaweedfs-volume` node stores data chunks across the cluster. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry-standard interface for storing and retrieving files via HTTP. |
| **IaC** | Infrastructure as Code — managing servers and networks through declarative config files (like `profile_infra.yaml`) instead of manual setup. |
| **Init** | The first process started at boot (PID 1). Common options: `systemd`, `OpenRC` (used by Alpine), `runit`. Determines how services are managed. |
| **Telemetry** | Automated collection of metrics and state from nodes — here, the `lab-runner` probes each node to discover running services, roles, and health. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:14 PM EST.*
