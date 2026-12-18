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
| Model / Hardware | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Definitions

| Category | Roles |
|---|---|
| **Defined** (intent) | `diskless-alpine-worker` |
| **Detected** (observed) | *(none)* |
| **Future** (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed, S3-compatible object storage to the cluster.

### Services

No services are defined, detected, or planned at this time. The empty service arrays (`defined: []`, `detected: []`, `future: []`) confirm this node is a pure compute resource. Any workloads will be added to `profile_infra.yaml` under `worker-01.services.defined` with the standard schema: `name`, `port`, `unit`, and `state`.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and telemetry pipeline. Registration typically involves:

1. Adding the node's endpoint details to `~/homelab-iac/inventory.json`.
2. Ensuring SSH connectivity from the control plane.
3. Confirming the node appears in telemetry collection via `lab-runner/telemetry_payload.py`.

### Telemetry & Drift Detection

The telemetry pipeline (`lab-runner/telemetry_payload.py`) reads `inventory.json`, collects live telemetry from reachable nodes, and merges it with the declarative profile. For `worker-01`, the telemetry collector currently reports the node as **unreachable**, which is why `status.detected` is `unreachable` and `roles.detected` is empty.

The drift flag (`drift: present`) is raised because the defined state (`active`) does not match the detected state (`unreachable`). Once the node is brought online and discovered, drift should resolve to `none` — assuming the runtime state matches the declared intent.

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. Key operational considerations:

- **No persistent root filesystem** — all writes are ephemeral. Any configuration changes are lost on reboot.
- **Init system** — templated via `${INVENTORY.worker-01.init}`. Alpine typically uses OpenRC or BusyBox init.
- **Docker support** — templated via `${INVENTORY.worker-01.docker}`. If enabled, containers can run with overlay storage in RAM.

### Bringing the Node Online

To resolve the current drift and activate `worker-01`:

1. **Verify physical/network connectivity** — confirm the node is powered on and reachable on the management network.
2. **Check PXE boot infrastructure** — ensure the DHCP/TFTP server is serving the correct Alpine diskless image.
3. **Update `inventory.json`** — populate the `${INVENTORY.worker-01.*}` variables with actual values.
4. **Set `registered: true`** in `profile_infra.yaml` once the node is confirmed operational.
5. **Run telemetry collection** — execute `build_topology_json(live=True)` to confirm the node is discovered and its state aligns with defined intent.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will run a SeaweedFS volume server process. This would involve:

- Adding a service entry under `worker-01.services.defined` with the SeaweedFS volume port and systemd unit.
- Configuring the SeaweedFS master server to recognize this node as a volume target.
- Ensuring sufficient RAM for the volume server's in-memory index and write buffer.

This expansion would transform `worker-01` from a pure compute node into a hybrid compute/storage resource, adding horizontally-scalable object storage to the homelab.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface rather than a local disk. |
| **iPXE** | An open-source network boot firmware that extends PXE with additional protocols (HTTP, iSCSI, etc.). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, e.g., `worker-01.homelab.local`. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for compatible storage systems. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (observed) state of a node. |
| **TLA** | Three-Letter Acronym — a term written in all caps (e.g., PXE, S3, FQDN). |
| **SeaweedFS** | An open-source distributed object storage system designed for billions of files, offering S3-compatible APIs. |
| **Init** | The initialization system that starts processes when a machine boots (e.g., systemd, OpenRC). |
| **RAM disk** | A portion of RAM treated as a block device, used here as the root filesystem for diskless operation. |
| **IaC** | Infrastructure as Code — the practice

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:54 AM EST.*
