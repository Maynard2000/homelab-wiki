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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field likely references a netboot image (e.g., Alpine Extended or Vanilla) rather than a traditional installation. The init system is expected to be OpenRC (Alpine's default), though the exact value is resolved from inventory at render time.

### Endpoint & Network Identity

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`) in the cluster registry. This means it has not yet completed the onboarding handshake — it is defined in IaC intent but not yet acknowledged by the discovery layer.

### Role Definitions

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role of `seaweedfs-volume` is explicitly excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. This means the gap between defined and detected roles is expected and not flagged as a configuration error beyond the node being unreachable.

### Services

No services are defined, detected, or planned in the current manifest. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When the `seaweedfs-volume` role is activated, a corresponding service entry (likely a `seaweedfs-filer` or `seaweedfs-volume` systemd unit with a designated port) will be added to this section.

## Deployment & Wiring

### Registration & Discovery

The node's `registered: false` status means it has not been onboarded into the cluster's service registry. To bring it online:

1. **Network boot** — PXE/DHCP configuration must point the node's MAC address to the correct boot image.
2. **Inventory entry** — Ensure `~/homelab-iac/inventory.json` contains a `worker-01` key with resolved values for `ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, and `docker`.
3. **Profile render** — Run the IaC pipeline to expand `${INVENTORY.worker-01.*}` templates into `profile_infra.yaml`.
4. **Discovery probe** — The telemetry system (`lab-runner/telemetry_payload.py`) will attempt to reach the node. Until it responds, `status.detected` remains `unreachable` and `drift` stays `present`.

### Telemetry Integration

The telemetry collector reads `inventory.json` and merges node metadata via `_merged_meta()`. For `worker-01`, the default metadata assigns:

- `role_badge`: `"WORKER"`
- `purpose`: `"Cluster node."`
- `expected_services`: `[]`

Since no services are defined, the telemetry payload will report an empty service list. Once services are added to `profile_infra.yaml`, the telemetry loop will automatically pick them up and include them in topology reports.

### Drift Resolution

Drift is present because `status.defined: active` but `status.detected: unreachable`. Resolution requires:

1. Confirming the node is physically powered and network-connected.
2. Verifying DHCP/PXE infrastructure is serving the correct boot image.
3. Ensuring the IP assigned matches `${INVENTORY.worker-01.ip}`.
4. Confirming SSH is reachable on `${INVENTORY.worker-01.ssh_port}`.

Once the node boots and responds to discovery, `status.detected` should transition to `active`, and drift will clear to `none`.

### Future: SeaweedFS Volume Service

When the `seaweedfs-volume` role is activated, expect:

- A new service entry in `services.defined` with a unit name (e.g., `seaweedfs-volume.service`) and a port.
- The node will require sufficient RAM to serve as a volume server (data cached in memory or backed by remote storage).
- Network wiring will need firewall rules to expose the SeaweedFS volume port to cluster peers.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address (e.g., `worker-01.lab.local`). |
| **S3** | Amazon Simple Storage Service — the de facto API standard for object storage; SeaweedFS is S3-compatible. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). |
| **RAM disk** | A portion of memory used as if it were a disk — ephemeral, fast, lost on reboot. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd). |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage and POSIX file systems. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining a network. |
| **MAC address** | Media Access Control address — a unique hardware identifier for network interfaces. |
| **Telemetry** | Automated collection of runtime metrics and state from cluster nodes. |
| **State semantics** | The three-state model used in this lab: `defined` (intent), `detected` (reality), `future` (planned). |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:12 PM EST.*
