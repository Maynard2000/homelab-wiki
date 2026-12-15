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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source Template |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` are compared.

### Services

No services are defined, detected, or planned at this time. The empty service arrays (`defined: []`, `detected: []`, `future: []`) confirm this node is a pure compute target with no persistent daemons.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and telemetry pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which show `registered: true`.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) builds a topology JSON from `inventory.json`. For each node, it merges metadata including `role_badge`, `purpose`, and `expected_services`. Because `worker-01` has no defined services, its `expected_services` list will be empty. The telemetry collector will attempt to reach the node's endpoint; since the node is currently unreachable, no runtime data is gathered, which explains the `detected: unreachable` status.

### Drift Resolution

Drift is present because the operator has declared the node `active` with role `diskless-alpine-worker`, but discovery cannot confirm either. To resolve:

1. **Verify network reachability** — confirm the node is powered on, PXE-booted, and has a valid IP assignment matching `${INVENTORY.worker-01.ip}`.
2. **Register the node** — set `registered: true` in the inventory once connectivity is confirmed.
3. **Re-run discovery** — the next telemetry cycle should detect the node and populate `detected` roles and services.
4. **Confirm role match** — ensure the running OS reports as an Alpine diskless worker so `detected` aligns with `defined`.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, expect:

- A SeaweedFS volume server process running on the node.
- New entries in `services.defined` with a port and systemd unit.
- The node transitioning from ephemeral compute to a stateful (but still diskless-boot) storage participant.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image via DHCP/TFTP. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard for storing files via HTTP PUT/GET. SeaweedFS offers S3-compatible storage. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `worker-01.lab.local`), including both hostname and domain suffix. |
| **Drift** | A mismatch between what the operator *declared* should be running (`defined`) and what discovery actually *observes* (`detected`). Drift signals configuration gaps or outages. |
| **Diskless** | A node with no local boot drive; the OS loads entirely into RAM over the network. Reboots return the system to a pristine state instantly. |
| **SeaweedFS** | An open-source distributed file system optimized for small files, providing an S3-compatible object store and a POSIX-like volume layer. |
| **Telemetry** | Automated collection of runtime metrics and state from nodes, used here to detect services, roles, and health without manual inspection. |
| **IaC** | Infrastructure as Code — managing servers and network config through declarative files (YAML/JSON) rather than manual CLI commands. |
| **Systemd unit** | A service definition file (`.service`) that tells Linux how to start, stop, and monitor a daemon. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 06:45 PM EST.*
