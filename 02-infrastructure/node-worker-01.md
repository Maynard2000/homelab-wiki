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
| Status (detected) | unreachable |
| Drift | present |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | *(none)* |

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime.

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS image is delivered over the network at boot. Alpine Linux is the chosen base — its ~5 MB minimal ISO footprint and musl libc make it ideal for RAM-only operation. The `init` and `docker` fields are templated, indicating the node's init system (likely OpenRC, Alpine's default) and container runtime support are inventory-driven rather than hardcoded.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The node is **not registered** in the cluster's authoritative registry. This is consistent with its `unreachable` detected status — it has not completed the registration handshake or is not currently powered on. Registration would typically involve the node announcing itself via the telemetry pipeline (`lab-runner/telemetry_payload.py`), which collects node metadata and merges it with the inventory.

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. SeaweedFS is a distributed object store with S3-compatible APIs. When activated, `worker-01` would serve as a volume server node, storing chunks across the cluster's ephemeral or network-attached storage. This would complement existing storage roles and provide horizontal scalability.

### Services

No services are defined, detected, or planned at this time. The empty service lists mean:

- No systemd units or init scripts are declared for this node.
- No ports are opened or monitored.
- The telemetry collector (`telemetry_payload.py`) will report zero `expected_services` for this node.

When services are eventually defined (e.g., a SeaweedFS volume server), they will follow the standard pattern used across the cluster: a `name`, `port`, `unit`, and `state` entry in `profile_infra.yaml`.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot infrastructure. The typical flow:

1. **PXE boot** — the node's NIC broadcasts a DHCP request, receives an IP and boot image reference.
2. **Image delivery** — a minimal Alpine Linux initramfs is loaded into RAM via TFTP or HTTP.
3. **Root filesystem** — the node mounts a read-only squashfs or overlay-fs, or runs entirely in tmpfs.
4. **Registration** — once booted, the node contacts the telemetry pipeline to announce itself.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script builds a topology JSON by reading `inventory.json` and collecting live telemetry. For `worker-01`, the default metadata would be:

```python
{"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []}
```

Since the node is currently unreachable, live telemetry collection will skip it or report it as down. The `build_topology_json()` function reads from `INV_JSON` (the inventory file) and merges node metadata — `worker-01` will appear in the topology with its defined roles but no detected state.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) needs resolution. Steps:

1. **Power on / verify network** — confirm the node is physically connected and PXE-bootable.
2. **Check DHCP/TFTP** — ensure the network boot infrastructure is serving the correct image.
3. **Verify registration** — once booted, confirm the node appears in telemetry and its detected status updates to `active`.
4. **Re-run discovery** — trigger a discovery scan to refresh `detected` fields in `profile_infra.yaml`.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect:

- A new service entry in `profile_infra.yaml` with a SeaweedFS volume server unit.
- A dedicated port (typically `8080` for SeaweedFS volume servers, though this will be inventory-templated).
- Potential integration with the cluster's S3-compatible API layer.
- The node's ephemeral RAM storage would need to be backed by network-attached or distributed storage to persist data across reboots.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local storage device. Used here for diskless provisioning. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. SeaweedFS provides S3-compatible storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple, lightweight file transfer protocol often used during network boot to deliver initial images. |
| **DHCP** | Dynamic Host Configuration Protocol — the network protocol that assigns IP addresses to devices joining a network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a specific machine (e.g., `worker-01.homelab.local`). |
| **Drift** | The divergence between `defined` (what the operator intends) and `detected` (what the machine actually shows). Drift signals misconfiguration or downtime. |
| **Init** | The first process started at boot (PID 1). On Alpine Linux, this is typically OpenRC rather than systemd. |
| **SeaweedFS** | An open-source distributed object store designed for handling large amounts

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:47 AM EST.*
