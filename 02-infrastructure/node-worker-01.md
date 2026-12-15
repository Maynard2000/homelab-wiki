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
| Model / Hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the `init` and `docker` fields are especially important: they define how the root filesystem is assembled at boot (e.g., initramfs-based Alpine) and whether container runtimes are available in the ephemeral environment.

### Endpoint & Registration

| Field | Value |
|---|---|
| Registered | `false` |
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`), which explains why discovery cannot reach it and why `detected` status is `unreachable`. Registration is the prerequisite for the telemetry pipeline (`lab-runner/telemetry_payload.py`) to collect live metrics from this node. Until registration is completed, the node will remain in a permanent drift state — defined as `active` but invisible to the monitoring layer.

### Roles

| Phase | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The single defined role — `diskless-alpine-worker` — has not been observed at runtime. The future role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`, so it does not contribute to the current drift flag.

### Services

No services are defined, detected, or planned in the current manifest. This is consistent with a bare worker node whose purpose is to accept externally-scheduled workloads rather than run persistent daemons.

## Deployment & Wiring

### Bringing the Node Online

Since `worker-01` is unregistered and unreachable, the first deployment step is **registration**:

1. **Add inventory entry** — populate `~/homelab-iac/inventory.json` with the node's IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
2. **Set `registered: true`** in `profile_infra.yaml` under the `worker-01` node block.
3. **Network boot** — ensure PXE/DHCP infrastructure serves the Alpine diskless image to the node's MAC address.
4. **Verify reachability** — confirm SSH access on the configured `ssh_port` and that discovery can probe the node.

### Telemetry Integration

The telemetry pipeline in `lab-runner/telemetry_payload.py` builds a topology JSON from `inventory.json`. For `worker-01`, the default metadata assigns:

- `role_badge`: `"WORKER"`
- `purpose`: `"Cluster node."`
- `expected_services`: `[]`

Once registered, the telemetry collector will include this node in `build_topology_json(live=True)` output, resolving drift automatically if the detected state matches the defined state.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container in the boot image.
- Network-accessible storage targets (the diskless model implies data lives on remote or peer nodes).
- A systemd unit or init script to start the volume server at boot.
- Port and firewall rules added to `profile_infra.yaml` under `services.defined`.

Until then, `worker-01` remains a dormant compute slot — architecturally ready, operationally idle.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as an industry standard for storing files via HTTP. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lan`), including both hostname and domain. |
| **Drift** | A mismatch between what the operator *defined* (intent) and what the machine *actually* reports (reality). |
| **Diskless** | A node with no local storage for the OS; it boots into RAM over the network and discards state on reboot. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files, with S3-compatible APIs. |
| **Init** | The first process started at boot (PID 1); determines how services are managed (e.g., OpenRC on Alpine, systemd on most Linux distros). |
| **Telemetry** | Automated collection of metrics and status data from nodes, used for monitoring and drift detection. |
| **IaC** | Infrastructure as Code — managing servers and networks through declarative config files rather than manual setup. |
| **MAC Address** | Media Access Control address — a unique hardware identifier burned into a network interface, used by DHCP/PXE to identify machines on a local network. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:18 PM EST.*
