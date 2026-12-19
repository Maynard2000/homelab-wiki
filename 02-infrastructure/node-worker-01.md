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

Network identity is likewise templated:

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

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned at this time. The node is a clean slate — no systemd units, no Docker containers, no listening ports are declared.

---

## Deployment & Wiring

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reporting.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata by reading `inventory.json` and merging it with a metadata overlay. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

Because the node is unreachable, `collect_telemetry()` will not return live data for it. The topology JSON builder (`build_topology_json`) will include the node entry but with no runtime observations.

### Drift Resolution

Drift is currently `present` because the defined state says `active` while the detected state says `unreachable`. To resolve:

1. **Verify network boot** — confirm PXE/DHCP is serving the correct Alpine image to the node's MAC address.
2. **Check inventory.json** — ensure `${INVENTORY.worker-01.ip}` resolves to a reachable address on the lab network.
3. **SSH reachability** — once the node boots, confirm SSH on the templated port responds.
4. **Re-run discovery** — trigger the telemetry collector to update the `detected` fields in `profile_infra.yaml`.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container.
- A systemd unit (e.g., `seaweedfs-volume.service`) declared under `services.defined`.
- A port assignment (SeaweedFS volume server defaults to `8080`).
- Network-accessible storage backends or RAM-disk mounts for volume data.

This would be added to `profile_infra.yaml` under `worker-01.services.defined` following the same pattern used by other nodes (e.g., `qdrant.service` on `agx-orin`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.lab.local`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage. |
| **RAM** | Random-Access Memory — volatile memory; a diskless node runs entirely from RAM. |
| **Drift** | A mismatch between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). |
| **SeaweedFS** | An open-source distributed file system providing S3-compatible object storage with horizontal scalability. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled manifests rather than manual configuration. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages units (services, mounts, timers). |
| **Telemetry** | Automated collection of runtime metrics and state from nodes, used for monitoring and drift detection. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., RAM, SSH). |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:03 AM EST.*
