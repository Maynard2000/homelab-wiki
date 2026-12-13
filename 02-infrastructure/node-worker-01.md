# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data migration concerns.

The node currently runs **no defined services** (`services.defined: []`, `services.detected: []`). It is a bare compute resource, ready to accept workloads as the cluster's needs evolve. Its `future` role of `seaweedfs-volume` indicates a planned expansion into distributed object storage, which would give the cluster a horizontally-scalable S3-compatible layer.

### Current Status

| Field | Value |
|---|---|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | diskless-alpine-worker |

Defined and detected states are in full alignment — no drift.

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments.

| Property | Source |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field refers to a netboot image (typically Alpine Linux running from RAM). The init system and Docker availability are declared in inventory but not yet exercised — no services are defined or detected.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three are resolved from `inventory.json` at render time. No hardcoded IPs or hostnames appear in `profile_infra.yaml`.

### Services

The services block is intentionally empty across all three states:

| State | Defined | Detected | Future |
|---|---|---|---|
| Services | `[]` | `[]` | `[]` |

No systemd units, no Docker containers, no listening ports. The telemetry collector (`lab-runner/telemetry_payload.py`) will still enumerate any services that appear at runtime and merge them into `expected_services`, so if something is manually started it will be caught on the next telemetry pass.

### Role Roadmap

| Phase | Role | Notes |
|---|---|---|
| Current | diskless-alpine-worker | Stateless compute |
| Future | seaweedfs-volume | Distributed S3 storage |

The `seaweedfs-volume` future role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. When activated, it will require at minimum a SeaweedFS volume server unit, a defined port, and likely persistent or replicated storage — a significant departure from the current diskless model.

## Deployment & Wiring

### Network Boot & Registration

The node is marked `registered: true` in `profile_infra.yaml`, meaning the IaC layer considers it part of the managed fleet. Network boot (PXE/iPXE) delivers the Alpine kernel and initramfs; the node mounts its root filesystem as a tmpfs or RAM disk. SSH access is available once the network stack is up, using the credentials and port defined in inventory.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects live telemetry from all registered nodes. For `worker-01`, the default metadata payload assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty)

The script's `_merged_meta()` function reads `profile_infra.yaml` and appends any defined service units to the expected list. Since `worker-01` has no defined services, the expected list stays empty. If a service is later added to the profile, it will automatically appear in telemetry expectations without code changes.

### Drift Monitoring

Drift is calculated by comparing `defined` vs. `detected` states. For `worker-01`, both are `active` with matching roles, so drift is `none`. The `future` state (`seaweedfs-volume`) is explicitly excluded from drift math. This means the node will not generate false-positive drift alerts when the future role is planned but not yet implemented.

### Playbook & Automation Notes

No Ansible playbooks or systemd units are currently referenced for `worker-01` in the canonical files. Deployment is handled entirely through:

1. **Network boot infrastructure** (PXE server, DHCP, TFTP) — outside the scope of `profile_infra.yaml`.
2. **Inventory injection** — `inventory.json` provides all hardware and endpoint details.
3. **Telemetry polling** — `telemetry_payload.py` monitors the node's status passively.

When `seaweedfs-volume` is activated, expect new entries in the `services.defined` block (unit name, port, state) and corresponding Ansible or systemd provisioning steps.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from the network instead of a local disk. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable config files rather than manual processes. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state on a node. Zero drift means the node matches its declared configuration. |
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot — ideal for diskless, stateless nodes. |
| **SeaweedFS** | An open-source distributed object storage system designed for horizontal scaling and S3 compatibility. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`). |
| **Telemetry** | Automated collection of metrics and status data from nodes, used for monitoring and drift detection. |
| **Systemd unit** | A service definition file used by the systemd init system to manage processes (start, stop, restart, enable at boot). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:55 AM EST.*
