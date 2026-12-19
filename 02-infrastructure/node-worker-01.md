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

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a future SeaweedFS volume server that would provide distributed, S3-compatible object storage across the cluster.

### Services

No services are defined, detected, or planned at this time. The node is intentionally bare. When workloads are assigned, they will be declared under `services.defined` with `name`, `port`, `unit`, and `state` fields, following the same pattern used on other nodes (e.g., `qdrant.service` on port `6333`, `llama-server.service` on port `8080`).

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and telemetry pipeline. Registration would involve:

1. Adding the node's endpoint details to `~/homelab-iac/inventory.json`.
2. Ensuring SSH connectivity from the control plane.
3. Confirming the node appears in telemetry collection via `lab-runner/telemetry_payload.py`, which reads `inventory.json` and builds a topology map.

### Telemetry & Drift Detection

The telemetry pipeline (`telemetry_payload.py`) collects live data from registered nodes and compares it against the `defined` state in `profile_infra.yaml`. Because `worker-01` is unregistered and unreachable, the telemetry collector cannot observe it, which is why `detected` fields are empty and drift is flagged as `present`.

Once the node is reachable and registered, the discovery process will:

- Probe the endpoint at the configured IP and SSH port.
- Detect running services and roles.
- Populate `services.detected` and `roles.detected`.
- Recalculate drift by comparing detected vs. defined state.

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE). The boot process typically involves:

1. **PXE boot** — the node's NIC requests an IP via DHCP and fetches a boot image via TFTP.
2. **Initramfs** — a minimal Alpine initramfs loads into RAM.
3. **Root filesystem** — either a full RAM disk or a network-mounted root (NFS/iSCSI), depending on the workload requirements.
4. **Service startup** — any defined systemd units or init scripts execute from the ephemeral environment.

Because the node runs entirely in RAM, all state is lost on reboot. This is by design — it enforces immutability and eliminates configuration drift at the OS level.

### Planned Integration: SeaweedFS Volume Server

The `future` role `seaweedfs-volume` suggests the node will eventually run a SeaweedFS volume server. When activated, this would involve:

- Adding a `seaweedfs-volume` service entry under `services.defined` with the appropriate port, systemd unit, and state.
- Configuring the SeaweedFS volume server to use ephemeral or remote-backed storage.
- Registering the volume with the cluster's SeaweedFS master/filer nodes (if deployed).

This would transform `worker-01` from a bare compute node into a storage-contributing member of the cluster, adding horizontally-scalable object storage capacity without requiring local disks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local storage device. |
| **iPXE** | An open-source network boot firmware that extends PXE with additional protocols (HTTP, iSCSI, etc.). |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol commonly used during network boot to deliver boot images. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network automatically. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **iSCSI** | Internet Small Computer Systems Interface — a protocol that allows block-level storage access over IP networks. |
| **RAM disk** | A portion of RAM treated as a block device, used here as the ephemeral root filesystem. |
| **Initramfs** | Initial RAM filesystem — a temporary root filesystem loaded into memory during boot, used before the real root is mounted. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object storage. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage and a POSIX-like file system, designed for high throughput. |
| **Drift** | The difference between the operator-defined desired state and the machine-observed actual state. Drift signals misconfiguration or unreachable nodes. |
| **Telemetry** | Automated collection of runtime data (service status, roles, loaded models) from cluster nodes for monitoring and drift detection. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through declarative, machine-readable configuration files rather than manual processes. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:47 AM EST.*
