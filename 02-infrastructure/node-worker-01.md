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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs or hardware details into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS image is delivered over the network at boot. Alpine Linux is the chosen base — its ~5 MB minimal ISO footprint and musl libc make it ideal for RAM-only operation. The `init` and `docker` fields are templated, suggesting the node may run either a traditional init system or container-native workloads depending on how `inventory.json` is configured.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The node is **not registered** (`registered: false`) in the cluster inventory. This means it is not yet discoverable by the telemetry pipeline or service-monitoring tooling. Registration would typically involve adding the node to the discovery scan scope and ensuring its SSH endpoint is reachable from the control plane.

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is significant. SeaweedFS is a distributed file system optimized for small files and S3-compatible object storage. When this role is activated, `worker-01` would serve as a volume server in a SeaweedFS cluster, providing the homelab with horizontally-scalable, replication-capable object storage. This would complement existing services like Qdrant (vector DB on `agx-orin`) by providing a durable, S3-accessible backend for model artifacts, backups, or RAG document stores.

### Services

No services are currently defined, detected, or planned in the `services` block. The `services.defined: []` array is empty, meaning no systemd units, Docker containers, or port bindings are declared for this node. This is consistent with its diskless-worker role — it is a raw compute resource, not a service host.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` requires network boot infrastructure. The typical flow:

1. **PXE boot** — the node's NIC requests an IP via DHCP and fetches a boot image via TFTP/HTTP.
2. **Initramfs** — Alpine's initramfs loads into RAM, mounts a tmpfs root.
3. **Post-boot config** — cloud-init or a custom script pulls configuration from the homelab's automation layer (Ansible playbooks, or a fetch-and-exec pattern from `~/homelab-iac`).

### Ports & Connectivity

Since no services are defined, no ports are currently bound. The only expected network exposure is:

- **SSH** (`${INVENTORY.worker-01.ssh_port}`) — for administrative access and Ansible provisioning.
- **PXE/DHCP/TFTP** — inbound during boot only, handled by the network infrastructure (not the node itself).

When the `seaweedfs-volume` role is activated, expect new port bindings for SeaweedFS volume server traffic (typically port `8080` for HTTP API and a separate port for volume data transfer). These would be declared in `profile_infra.yaml` under `worker-01.services.defined` with corresponding `unit` and `state` fields.

### Drift Resolution

The current drift (`defined: active`, `detected: unreachable`) needs resolution. Steps:

1. **Verify physical/network connectivity** — confirm the node is powered on and reachable on the lab network.
2. **Register the node** — set `registered: true` in `profile_infra.yaml` once the node is online.
3. **Run discovery** — trigger the telemetry collector (`lab-runner/telemetry_payload.py`) to update `detected` state.
4. **Reconcile** — ensure `detected` roles and services match `defined` intent.

### Integration with Telemetry

The telemetry pipeline (`telemetry_payload.py`) reads `inventory.json` and builds a topology map. Since `worker-01` is unregistered and unreachable, it will appear in the topology with `status: unreachable` and no detected services. Once brought online and registered, it will begin reporting its actual state, and the drift flag should clear.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. Used here for diskless provisioning. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network automatically. Required for PXE boot. |
| **TFTP** | Trivial File Transfer Protocol — a lightweight file transfer protocol used during PXE boot to deliver boot images. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. SeaweedFS provides an S3-compatible interface. |
| **SeaweedFS** | An open-source distributed storage system designed for small files at scale, with S3-compatible API support. |
| **RAM-only** | A system that runs entirely in volatile memory (RAM). All state is lost on reboot — ideal for stateless, ephemeral workloads. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Indicates configuration divergence or connectivity issues. |
| **Init** | The first process started at boot (PID 1). Determines how services are managed (e.g., systemd, OpenRC, BusyBox init). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:01 AM EST.*
