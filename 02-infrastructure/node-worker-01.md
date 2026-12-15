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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hard-coding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the `init` and `docker` fields are especially important — they describe how the node bootstraps its runtime environment from the network image rather than from a locally installed OS.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The `registered: false` flag means the node has **not yet been onboarded** into the cluster's discovery and telemetry pipeline. Until registration is completed, the telemetry collector (`lab-runner/telemetry_payload.py`) will not include it in live topology reports, and the node will continue to show as `unreachable` in drift calculations.

### Roles

| Phase | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The empty `detected` list confirms the node has never successfully reported its role at runtime. The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml` — only `defined` vs. `detected` mismatches generate drift alerts.

### Services

No services are defined, detected, or planned in the current profile. This is consistent with a diskless worker: services are expected to be injected dynamically by the cluster scheduler rather than managed as persistent systemd units on the node itself.

---

## Deployment & Wiring

### Bringing the Node Online

Since `worker-01` is unregistered and unreachable, the first step is network boot and registration:

1. **PXE boot** — the node's MAC address must be registered in the DHCP/PXE infrastructure so it receives a boot image (Alpine Linux netboot or custom initramfs).
2. **Inventory entry** — ensure `inventory.json` contains a `worker-01` key with `ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, and `docker` fields populated.
3. **Profile render** — run the IaC pipeline to expand `${INVENTORY.worker-01.*}` templates into `profile_infra.yaml`.
4. **Registration flag** — flip `registered: true` in the node's YAML block once the node is reachable and verified.
5. **Telemetry pickup** — after registration, `telemetry_payload.py` will include the node in `build_topology_json()` output, and drift detection will begin comparing `defined` vs. `detected` states.

### Ports & Network

No service ports are currently defined for `worker-01`. When the `seaweedfs-volume` role is activated, expect new port entries (SeaweedFS volume server typically uses ports in the 8080–8090 range, though the exact values will be templated via `${INVENTORY.worker-01.services.*}`).

### Systemd & Playbooks

Because the node is diskless and runs no persistent services, there are **no systemd units** to manage on the node itself. Any workload orchestration will be driven externally — likely via Ansible playbooks in `~/homelab-iac` that SSH into the node, push ephemeral containers or processes, and tear them down on completion.

The `service-bringup-sop.md` runbook governs how new services are introduced across the cluster. When `worker-01` eventually hosts services (e.g., SeaweedFS), that SOP will apply: define the service in `profile_infra.yaml`, deploy the unit, verify detection, and confirm drift clears.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for performing a task consistently. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution on a machine over a network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), including both hostname and domain suffix. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Drift signals that something has changed or a node is not behaving as declared. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable configuration files rather than manual processes. |
| **RAM** | Random Access Memory — volatile, high-speed memory used while a machine is running. A diskless node runs entirely from RAM. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system that provides S3-compatible object storage, HDFS-like file systems, and volume management. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for storing and retrieving data blobs over HTTP. |
| **Telemetry** | Automated collection and transmission of measurements or status data from remote nodes to a central monitoring system. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; it starts, stops, and monitors services (called "units"). |
| **Init** | Initialization system — the first process that runs at boot and manages all other processes. On diskless nodes, this is often a minimal initramfs or busybox init. |
| **Ansible

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:24 AM EST.*
