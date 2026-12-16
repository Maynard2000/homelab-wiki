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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly in the manifest.

| Spec | Source Template |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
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

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned in the current manifest. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When services are added, they will follow the standard pattern used by other nodes (e.g., `agx-orin`): a `name`, `port`, `unit` (systemd unit file), and `state` (`enabled` or `on-demand`).

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects node metadata for topology reporting. For `worker-01`, the default payload assigns:

- **role_badge:** `WORKER`
- **purpose:** `Cluster node.`
- **expected_services:** `[]` (empty)

The script merges any services defined in `profile_infra.yaml` into `expected_services` at runtime. Since `worker-01` has none, the list remains empty.

---

## Deployment & Wiring

### Registration Status

`worker-01` is **not registered** (`registered: false`). This means it has not been onboarded into the active discovery and management pipeline. Contrast with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively monitored.

### Drift & Unreachable State

The node's `status.detected` is `unreachable` while `status.defined` is `active`. This drift indicates the node is either powered off, not yet network-booted, or missing from the discovery agent's scan range. Because it is diskless, an unreachable state may simply mean the PXE boot server is not serving this node's image, or the node has not been physically connected.

### Bringing the Node Online

To resolve drift and bring `worker-01` into alignment:

1. **Verify inventory values** — Confirm `inventory.json` contains valid entries for all `${INVENTORY.worker-01.*}` templates (IP, SSH port, FQDN, hardware model, RAM, OS, init, docker).
2. **PXE / network boot** — Ensure the boot server is configured to serve the Alpine diskless image to this node's MAC address.
3. **SSH reachability** — Once booted, confirm SSH access on the configured port.
4. **Discovery agent pickup** — The telemetry collector should detect the node on its next scan cycle, updating `status.detected` to `active` and populating `roles.detected`.
5. **Set `registered: true`** — After successful onboarding, flip the registration flag in the node YAML.

### Ports & systemd

No ports or systemd units are currently assigned. When the `seaweedfs-volume` future role is activated, expect a new service entry with a dedicated port (SeaweedFS typically uses 8080 for volume serving, 9333 for the master) and a corresponding systemd unit.

### Playbooks & IaC

All configuration flows through `~/homelab-iac/profile_infra.yaml`. Changes to `worker-01`'s roles, services, or hardware specs should be made in `inventory.json` (for templated values) or directly in the node's YAML block (for structural changes like adding services). The `schema_version: '1.0'` and `inventory_snapshot` timestamp track when the manifest was last rendered.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files rather than manual processes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.homelab.local`). |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object stores. |
| **RAM** | Random Access Memory — volatile memory; a diskless node runs entirely from RAM. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **Drift** | A mismatch between *defined* (intended) state and *detected* (actual) state in the homelab inventory. |
| **SeaweedFS** | An open-source distributed object storage system designed for high performance with small files. |
| **systemd** | The init system and service manager used by most modern Linux distributions; manages unit files for services. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from initial letters (e.g., RAM, SSH). |
| **MAC address** | Media Access Control address — a unique hardware identifier burned into a network interface, used by PXE to identify boot targets. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:25 AM EST.*
