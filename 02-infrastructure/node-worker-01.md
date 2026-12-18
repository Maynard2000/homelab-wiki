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

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned in the current manifest:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This is consistent with the diskless-worker pattern — the node is a blank slate that accepts workloads on demand rather than running persistent daemons.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Until registration is complete, the node will not appear in live topology queries built by `telemetry_payload.py`'s `build_topology_json()` function, which reads from `inventory.json` and merges metadata from `_merged_meta()`.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects live data from registered nodes and compares it against the `defined` state in `profile_infra.yaml`. Because `worker-01` is unregistered and unreachable, the telemetry collector cannot observe it. The drift flag (`drift: present`) reflects this gap: the operator intends the node to be `active`, but discovery sees nothing.

To resolve drift:

1. **Register the node** — set `registered: true` in `profile_infra.yaml` once the node is physically present and network-reachable.
2. **Populate inventory** — ensure `inventory.json` contains concrete values for all `${INVENTORY.worker-01.*}` templates (IP, SSH port, RAM, OS, etc.).
3. **Verify reachability** — confirm SSH access on the configured `ssh_port` so the discovery agent can probe the node and populate `detected` fields.

### Planned Service: SeaweedFS Volume Server

When the `seaweedfs-volume` future role is activated, the node will run a SeaweedFS volume server process. This would involve:

- Defining a systemd unit (e.g., `seaweedfs-volume.service`) in the `services.defined` block.
- Assigning a port for volume server traffic.
- Ensuring the node has network-accessible ephemeral storage (tmpfs or RAM-backed) for volume data.
- Following the **Service Bringup SOP** (`homelab-iac/docs/runbooks/service-bringup-sop.md`) for standardized deployment.

### Network Considerations

As a diskless node, `worker-01` requires reliable PXE/DHCP infrastructure on the homelab network. The node's IP is templated rather than static in the manifest, suggesting it may receive its address via DHCP or a reservation managed outside `profile_infra.yaml`. The FQDN template (`${INVENTORY.worker-01.fqdn}`) should resolve via the cluster's internal DNS once the node is online.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network automatically. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `worker-01.homelab.local`). |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object stores. |
| **RAM** | Random Access Memory — volatile memory; data is lost on power-off, making it ideal for stateless/diskless nodes. |
| **tmpfs** | Temporary File System — a RAM-backed filesystem in Linux; fast but non-persistent. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Drift** | A mismatch between the operator's *defined* intent and the *detected* reality of a node. |
| **SeaweedFS** | An open-source distributed object storage system designed for small files at scale, with S3-compatible API. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., RAM, SSH). |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:32 PM EST.*
