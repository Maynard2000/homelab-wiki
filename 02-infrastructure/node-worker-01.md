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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the profile.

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

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (runtime) | *(none — unreachable)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current requirement.

### Services

No services are defined, detected, or planned at this time. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When services are added, they will follow the standard pattern used across the cluster: a `name`, `port`, `unit` (systemd unit file), and `state` (enabled/disabled).

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose of `"Cluster node."` to any node without explicit metadata. Since `worker-01` is currently unreachable, the telemetry collector cannot observe its runtime state. The `build_topology_json()` function reads `inventory.json`, merges metadata, and collects live telemetry — but `worker-01` will appear with no detected services or roles until it comes back online.

---

## Deployment & Wiring

### Registration Status

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been formally onboarded into the cluster's discovery and management pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, which are both `registered: true`.

### Bringing the Node Online

To resolve the current drift (`defined: active` vs. `detected: unreachable`), the following steps are needed:

1. **Network boot verification** — Confirm PXE/DHCP infrastructure is serving the Alpine diskless image to `worker-01`'s MAC address.
2. **Inventory population** — Ensure `~/homelab-iac/inventory.json` contains concrete values for all `${INVENTORY.worker-01.*}` templates (IP, SSH port, FQDN, hardware model, RAM, OS, init, Docker).
3. **Registration flag** — Set `registered: true` in `profile_infra.yaml` once the node is reachable and verified.
4. **Discovery refresh** — Run the telemetry collector with `live=True` to confirm the node appears in topology output with its expected role badge.

### Ports & systemd

No ports are currently assigned. When the `seaweedfs-volume` role is activated, a SeaweedFS volume server will need:

- A dedicated port (typically `8080` for S3 API or `9333` for master)
- A systemd unit (e.g., `seaweedfs-volume.service`) with `state: enabled`
- Entry added to `services.defined` in `profile_infra.yaml`

### Playbooks & Automation

As a diskless node, `worker-01` does not require traditional provisioning playbooks. Its configuration is stateless — every boot pulls a fresh image. Automation should focus on:

- **Image build pipelines** — CI/CD that produces the Alpine root filesystem image.
- **Network boot configuration** — DHCP/PXE/TFTP setup for the node's MAC address.
- **Health monitoring** — Integration with the telemetry pipeline to detect when the node becomes reachable and verify its role badge.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from a network interface instead of local storage. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network automatically. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol often used alongside PXE to deliver boot images. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `worker-01.homelab.local`). |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **Drift** | A mismatch between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). |
| **RAM disk** | A portion of RAM treated as block storage — used by diskless nodes as ephemeral scratch space. |
| **SeaweedFS** | An open-source distributed object storage system designed for horizontal scalability and small-file performance. |
| **systemd** | The init system and service manager used by most modern Linux distributions; manages unit files for services. |
| **Telemetry** | Automated collection of runtime metrics and state data from cluster nodes for monitoring and drift detection. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:33 AM EST.*
