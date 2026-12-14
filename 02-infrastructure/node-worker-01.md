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

Because the node is diskless, the `init` and `docker` fields are especially important — they define how the node bootstraps its runtime environment from the network image. Alpine Linux's `init` (typically OpenRC or BusyBox init) is lightweight and well-suited to ephemeral workloads.

### Endpoint

| Field | Template |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`) in the cluster inventory, which explains why discovery cannot reach it. Registration is the prerequisite for the telemetry pipeline to include the node in topology scans.

### Roles

| Phase | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. When activated, this role would transform `worker-01` into a SeaweedFS volume server — a distributed, S3-compatible object store — leveraging the node's ephemeral RAM-backed storage for high-throughput, low-latency writes.

### Services

No services are defined, detected, or planned at this time. The telemetry collector (`lab-runner/telemetry_payload.py`) will automatically merge any `services.defined` entries into the node's `expected_services` list once they are added to the profile.

## Deployment & Wiring

### Bringing the Node Online

Since `worker-01` is currently unreachable and unregistered, bringing it online requires several steps:

1. **Register in inventory** — Add the node's real IP, SSH port, and FQDN to `~/homelab-iac/inventory.json` under the `worker-01` key. Set `registered: true` in `profile_infra.yaml`.
2. **Network boot** — Configure PXE/DHCP to serve the Alpine Linux diskless image to the node's MAC address. The init system will mount a RAM disk and fetch any required overlays.
3. **[SSH](/glossary#ssh) access** — Ensure the node's SSH port (from inventory) is reachable on the cluster network and that the operator's key is authorized.
4. **Discovery pickup** — Once reachable, the telemetry pipeline's `collect_telemetry()` function will detect the node, populate `services.detected`, and update `status.detected` to `active`, resolving the drift.

### Port & Service Planning

When the `seaweedfs-volume` role is activated, expect new service entries in `services.defined` with a unit name (e.g., `seaweedfs-volume.service`), a port, and a state of `enabled`. The telemetry collector will then track whether the service is running on the node.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) will clear automatically once:

- The node is powered on and network-booted.
- It is registered in the inventory.
- The next telemetry scan runs with `live=True`.

No manual drift override is needed — the system is designed to self-heal once connectivity is restored.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a compatibility standard. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`). |
| **Drift** | A mismatch between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). |
| **SeaweedFS** | An open-source, horizontally-scalable distributed object store with S3-compatible API. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox — ideal for diskless/ephemeral nodes. |
| **OpenRC** | A dependency-based init system commonly used by Alpine Linux as an alternative to systemd. |
| **RAM disk** | A block device residing in volatile memory — data is lost on reboot, making it ideal for stateless workloads. |
| **Telemetry pipeline** | The automated process (`lab-runner/telemetry_payload.py`) that collects live node data and merges it with inventory metadata. |
| **Inventory** | The central JSON file (`inventory.json`) holding hardware specs, IPs, and credentials for all cluster nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:48 PM EST.*
