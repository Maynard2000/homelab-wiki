# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the manifest.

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

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has been declared in the IaC manifest but has not yet completed the registration handshake with the cluster's discovery or telemetry layer. Contrast this with `maynard-Z170N-Gaming-5` and `orin-nano`, which are both `registered: true`.

### Roles

| Phase | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (observed) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The empty `detected` list confirms the node is not currently reporting in. The `future` role `seaweedfs-volume` signals a planned transition: once the node is online and stable, it will host SeaweedFS volume server processes, contributing distributed object storage capacity to the cluster.

### Services

No services are defined, detected, or planned at this time. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This is consistent with a diskless worker that boots into a minimal Alpine environment — services will be added as the node's role solidifies.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM. Key deployment considerations:

- **No systemd units are declared** in the profile. The node does not run persistent services yet.
- **No ports are mapped.** With `services.defined: []`, there are no firewall rules or port-forwarding entries to manage.
- **No Ansible playbooks** are referenced in the current profile for this node. Deployment automation will be added when the `seaweedfs-volume` role is activated.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata from `inventory.json` and merges it with live telemetry. For `worker-01`, the telemetry collector would report:

- **Role badge:** `WORKER` (default fallback for cluster nodes)
- **Purpose:** `Cluster node.`
- **Expected services:** empty list (no services to probe)

Because the node is `unreachable`, telemetry collection will time out or skip this node. The drift flag (`drift: present`) is raised because the defined state (`active`) does not match the detected state (`unreachable`).

### Bringing the Node Online

To resolve drift and register the node:

1. **Verify network boot infrastructure** — ensure the PXE server is serving the correct Alpine image and that `worker-01` can reach it on the boot VLAN.
2. **Confirm inventory values** — check `~/homelab-iac/inventory.json` for accurate IP, SSH port, and FQDN entries under `worker-01`.
3. **Set `registered: true`** in `profile_infra.yaml` once the node is reachable and discovery confirms its presence.
4. **Re-run discovery** — the next telemetry cycle should flip `detected` status to `active` and populate the `detected` roles list.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect:

- A new service entry in `services.defined` with a SeaweedFS volume server unit (e.g., `seaweedfs-volume.service`) and a designated port.
- Potential disk or RAM-backed storage configuration for volume data.
- Integration with the cluster's S3-compatible API layer.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image over Ethernet at startup. |
| **IaC** | Infrastructure as Code — the practice of managing servers and networks through machine-readable config files (like YAML or JSON) instead of manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including both the hostname and the domain suffix (e.g., `worker-01.lab.local`). |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard. "S3-compatible" means a system speaks the same API as AWS S3. |
| **Drift** | A mismatch between what the config *says* should be running (defined) and what is *actually* observed (detected). Drift signals a problem or an unapplied change. |
| **Telemetry** | Automated collection of metrics and status data from running systems, used for monitoring and dashboards. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files with fast access. It provides an S3-compatible API. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and busybox. Popular in containers and diskless setups due to its tiny footprint (~5 MB base). |
| **Diskless** | A node with no local storage for the OS. It boots entirely from the network and runs in RAM, making it stateless and easy to replace. |
| **Ansible** | An open-source automation tool that configures and manages servers using YAML-based playbooks. |
| **Systemd** | The init system and service manager

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:55 AM EST.*
