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

Because the node is diskless, the OS field resolves to an Alpine Linux netboot image. The init system is expected to be OpenRC (Alpine's default), though the exact value is inventory-driven. Docker support is declared but no containers are currently defined or detected.

### Endpoint & Network Identity

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is registered (`registered: true`) in the cluster inventory, making it discoverable by telemetry and topology tooling. The `lab-runner/telemetry_payload.py` script reads `inventory.json` to build a topology map; `worker-01` appears there with a default role badge of `WORKER` and purpose `"Cluster node."` with an empty `expected_services` list — consistent with its bare state.

### Services

| Category | Services |
|---|---|
| Defined | *(none)* |
| Detected | *(none)* |
| Future | *(none)* |

No systemd units, no Docker containers, no listening ports. The node is intentionally idle from a service perspective.

## Deployment & Wiring

### Boot & Provisioning

As a diskless node, `worker-01` relies on network boot (PXE/iPXE or similar) to load its Alpine Linux kernel and initramfs into RAM. There is no persistent root filesystem. Any configuration changes — kernel parameters, boot-time scripts — must be delivered via the PXE boot environment or a network-mounted init script.

### Telemetry Integration

The node is picked up by `telemetry_payload.py`'s `build_topology_json()` function, which reads `inventory.json` and merges node metadata. Since `worker-01` has no defined services, its `expected_services` list remains empty. If services are added in the future, the telemetry script will automatically pick them up from the `services.defined` block in `profile_infra.yaml` and include them in the topology payload.

### Drift Monitoring

The `state_semantics` block in `profile_infra.yaml` defines three layers:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `worker-01`, defined and detected are identical (`active` / `diskless-alpine-worker`), so drift is `none`. The `future` role `seaweedfs-volume` is excluded from drift calculations per the schema rules.

### Planned Expansion: SeaweedFS Volume

The `future` role `seaweedfs-volume` signals that this node will eventually run a SeaweedFS volume server, providing distributed, S3-compatible object storage for the cluster. When activated, this would involve:

1. Adding a `seaweedfs-volume` service entry under `services.defined` with the appropriate port and unit name.
2. Ensuring the diskless boot image includes the SeaweedFS binary or a mechanism to fetch it at boot.
3. Configuring persistent or replicated storage targets, since the node itself has no local disk.

No ports, units, or systemd files are defined for this future role yet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **S3** | Amazon Simple Storage Service — the de facto standard API for object storage; SeaweedFS provides an S3-compatible layer. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`). |
| **Drift** | The difference between what the operator *intends* (defined) and what the machine is *actually doing* (detected). Zero drift means perfect alignment. |
| **Init system** | The first process started at boot that manages all other services (e.g., systemd, OpenRC). |
| **SeaweedFS** | An open-source distributed storage system optimized for small files, providing S3-compatible object storage. |
| **Telemetry payload** | A JSON structure collected by `telemetry_payload.py` that summarizes node status, roles, and services for monitoring dashboards. |
| **Diskless** | A node with no local storage for the OS; it boots into RAM over the network and has no persistent filesystem by default. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files (like `profile_infra.yaml`) rather than manual setup. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:32 AM EST.*
