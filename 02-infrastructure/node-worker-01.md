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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly in the manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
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

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Compare with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reporting.

### Roles

| Phase | Role | Notes |
|---|---|---|
| Defined | `diskless-alpine-worker` | Operator-authored intent |
| Detected | *(none)* | Node unreachable |
| Future | `seaweedfs-volume` | Planned S3 storage |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` mismatches trigger drift alerts.

### Services

No services are defined, detected, or planned in the current manifest. The telemetry collector (`lab-runner/telemetry_payload.py`) will populate `expected_services` from the `services.defined` list once the node is reachable and reporting.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The root filesystem is mounted as a `tmpfs` overlay. Any persistent state must be handled externally — typically via NFS, iSCSI, or a distributed store like the planned SeaweedFS volume server.

### Bringing the Node Online

Since the node is currently `unreachable` and `registered: false`, the following steps are needed:

1. **Inventory entry** — Ensure `inventory.json` contains a `worker-01` key with `ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, and `docker` fields.
2. **PXE boot** — Confirm the node's MAC address is registered in the DHCP/PXE server configuration and that the Alpine netboot image is served.
3. **SSH reachability** — Once booted, verify SSH connectivity on the templated port. The discovery pipeline should then flip `detected` status to `active`.
4. **Registration** — Update `registered: true` in `profile_infra.yaml` once the node is stable and integrated.

### Drift Resolution

Drift is currently `present` because `defined: active` but `detected: unreachable`. This is expected for a node that hasn't completed onboarding. Once the node boots and becomes reachable, discovery will reconcile the states and drift should clear to `none`.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container
- Network connectivity to the SeaweedFS master servers
- Sufficient RAM to serve as a data buffer (diskless constraint)
- A new `services.defined` entry in `profile_infra.yaml` with the appropriate port and systemd unit

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access to a machine. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **NFS** | Network File System — a protocol allowing a machine to mount remote directories over the network as if they were local. |
| **iSCSI** | Internet Small Computer System Interface — a protocol that delivers block-level storage over IP networks. |
| **tmpfs** | Temporary File System — a RAM-backed filesystem; data is lost on reboot. |
| **Drift** | A mismatch between the operator-defined desired state and the machine-observed actual state. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using three characters (e.g., PXE, SSH). |
| **SeaweedFS** | An open-source distributed object storage system designed for billions of files, offering an S3-compatible API. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **RAM** | Random Access Memory — volatile, high-speed memory used for running workloads; cleared on power loss. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:43 PM EST.*
