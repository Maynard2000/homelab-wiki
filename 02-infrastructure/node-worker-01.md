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
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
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

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned at this time. The node is a clean slate — no systemd units, no Docker containers, no listening ports.

---

## Deployment & Wiring

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reporting.

### Drift & Unreachability

The `drift: present` flag combined with `detected: unreachable` tells a clear story: the operator intends this node to be active, but discovery cannot reach it. Possible causes include:

- The node is physically powered off or disconnected.
- Network configuration (IP, VLAN, or firewall rules) has not been finalized.
- PXE boot has not been set up or the boot media is missing.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects telemetry from all nodes in `inventory.json`. For `worker-01`, the default metadata assigns `role_badge: "WORKER"` and `purpose: "Cluster node."` with an empty `expected_services` list. Because the node is unreachable, no live telemetry is collected — the topology JSON will reflect stale or absent data for this node.

### Bringing the Node Online

To resolve drift and bring `worker-01` into alignment:

1. **Verify physical/network connectivity** — confirm the node can reach the management network and that its IP matches `${INVENTORY.worker-01.ip}`.
2. **Complete PXE/diskless boot** — ensure the Alpine Linux netboot image is served and the node boots into RAM successfully.
3. **Set `registered: true`** in `profile_infra.yaml` once the node is reachable and operational.
4. **Run discovery** — allow the telemetry pipeline to detect the node and populate `roles.detected` and `services.detected`.
5. **Re-evaluate drift** — once detected state matches defined state, `drift` should clear to `none`.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, expect new entries under `services.defined` with a SeaweedFS volume server unit, a dedicated port, and a systemd service definition. This would transform `worker-01` from a bare compute node into a distributed storage participant, complementing the cluster's existing services.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same API for storing and retrieving files. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), as opposed to a short hostname. |
| **Drift** | A mismatch between what the operator *defined* (intent) and what the machine *actually* reports (reality). Drift signals that something needs attention. |
| **Diskless** | A machine with no local storage for the OS. It boots entirely from the network and runs in RAM. Rebooting wipes all state. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Services are defined as `.service` unit files managed by `systemctl`. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files. It provides an S3-compatible API and is often used for object storage in homelabs and clusters. |
| **Telemetry** | Automated collection of data from systems — in this context, metrics like uptime, running services, and loaded models — sent to a central dashboard or JSON file. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure (servers, networks, services) through machine-readable definition files rather than manual configuration. |
| **RAM** | Random Access Memory — volatile, fast memory used for running processes. In a diskless node, all OS and workload data lives here. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:45 PM EST.*
