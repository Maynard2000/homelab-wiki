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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across nodes without hard-coding IPs, RAM sizes, or OS versions.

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

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been formally onboarded into the cluster's discovery and telemetry pipeline. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reporting.

### Role Roadmap

| Phase | Role |
|---|---|
| Defined (current) | diskless-alpine-worker |
| Detected (runtime) | *(none — unreachable)* |
| Future (planned) | seaweedfs-volume |

The `seaweedfs-volume` future role would transform this node from a generic compute worker into a dedicated distributed storage node, adding an S3-compatible object store layer to the cluster.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs. The root filesystem is mounted as a RAM disk (tmpfs), and any persistent state must be handled externally — either via NFS, iSCSI, or a distributed filesystem like the planned SeaweedFS volume.

### Ports & Services

Currently **no ports are defined or detected**. The `services.defined` and `services.detected` arrays are both empty. When services are eventually assigned, they will follow the homelab convention:

- Each service declares a `name`, `port`, `systemd unit`, and `state` (enabled/disabled).
- Ports are registered in `profile_infra.yaml` under the node's `services.defined` block.
- The telemetry collector (`lab-runner/telemetry_payload.py`) reads these definitions and cross-references them against live probes to detect drift.

### Telemetry & Drift Detection

The telemetry pipeline in `lab-runner/telemetry_payload.py` builds a topology JSON from `inventory.json` and merges node metadata. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

Because the node is unreachable, discovery cannot confirm any runtime state. The drift flag (`drift: present`) is raised because the defined state says `active` while the detected state says `unreachable`.

### Bringing the Node Online

To resolve drift and register the node:

1. **Verify network boot** — confirm PXE/DHCP is serving the correct Alpine image to `worker-01`'s MAC address.
2. **Set `registered: true`** in `profile_infra.yaml` once the node is reachable and stable.
3. **Run discovery** — the telemetry collector will probe the node's SSH endpoint and populate `roles.detected` and `services.detected`.
4. **Follow the Service Bringup SOP** (`homelab-iac/docs/runbooks/service-bringup-sop.md`) if assigning services to the node.

### Playbook Integration

The node's configuration is managed through the `homelab-iac` repository. Changes to `profile_infra.yaml` or `inventory.json` are the source of truth. Ansible playbooks (if used) would target the node via its `${INVENTORY.worker-01.ip}` address and `${INVENTORY.worker-01.ssh_port}`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution over a network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lan`), including both hostname and domain. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Drift signals that something has changed or is misconfigured. |
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot — ideal for diskless, stateless nodes. |
| **SeaweedFS** | An open-source distributed object store that provides an S3-compatible API. It's designed for storing large amounts of small files across many nodes. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard for storing and retrieving data blobs over HTTP. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure (servers, networks, services) through machine-readable config files rather than manual processes. |
| **RAM disk** | A block of RAM treated as a storage device. Used here as the root filesystem for diskless operation. |
| **Telemetry** | Automated collection of data (metrics, status, logs) from systems to monitor health and state over time. |
| **Topology JSON** | A structured data file describing the layout of all nodes in the cluster, their roles, services, and connectivity — used by dashboards and automation. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:48 PM EST.*
