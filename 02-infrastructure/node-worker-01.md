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

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's current bare state.

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated from `inventory.json` via variable substitution in `profile_infra.yaml`:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

The node is **not yet registered** (`registered: false`), meaning it has not been onboarded into the active discovery loop. Its endpoint details — IP address, SSH port, and FQDN — are likewise pulled from inventory variables (`${INVENTORY.worker-01.ip}`, `${INVENTORY.worker-01.ssh_port}`, `${INVENTORY.worker-01.fqdn}`) and are not hardcoded in the profile.

### Role Definitions

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. This means the gap between defined and detected roles does not factor in the planned SeaweedFS expansion — drift is measured only against what is currently declared as active intent.

### Services

The node has an empty service list across all three states:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

No systemd units, Docker containers, or network listeners are declared. When services are eventually added, they will follow the same schema used on other nodes — a `name`, `port`, `unit` (systemd unit file), and `state` (`enabled` or `on-demand`). The telemetry pipeline in `telemetry_payload.py` iterates over `services.defined`, extracts the `unit` field (falling back to `name` if the unit is empty or contains an unresolved `${` template), and appends it to the `expected_services` list for monitoring.

### Telemetry Defaults

Because `worker-01` carries no explicit metadata beyond its role badge, the telemetry pipeline applies its `default()` function, which sets:

- `role_badge`: `"WORKER"`
- `purpose`: `"Cluster node."`
- `expected_services`: `[]`

This default is consistent with the node's minimal configuration and ensures it still appears in topology reports even without rich metadata.

---

## Deployment & Wiring

### Network & Access

The node's network identity is fully inventory-driven. To bring it online, the following inventory variables must be populated in `inventory.json`:

- `worker-01.ip` — the node's reachable IP address
- `worker-01.ssh_port` — SSH daemon port (typically `22`)
- `worker-01.fqdn` — fully qualified domain name for DNS resolution

Once these are set, the node can be registered by flipping `registered: true` in `profile_infra.yaml` and ensuring the discovery pipeline can reach it over SSH.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) indicates the node is declared active in intent but cannot be reached by the discovery mechanism. Resolution steps:

1. **Verify network reachability** — confirm the node is powered on, PXE-booted, and has a valid IP assignment.
2. **Check SSH access** — ensure the SSH port is open and credentials are configured in the inventory.
3. **Re-run discovery** — trigger the telemetry collection (`collect_telemetry()` in `telemetry_payload.py`) to refresh the `detected` state.
4. **Confirm role detection** — once reachable, the discovery pipeline should observe the `diskless-alpine-worker` role and update `roles.detected` accordingly.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container
- A systemd unit (e.g., `seaweedfs-volume.service`) with a designated port
- Network connectivity to other cluster nodes for replication
- A `services.future` entry in `profile_infra.yaml` specifying the unit, port, and state

This would transform `worker-01` from a bare compute resource into a distributed storage node, complementing the cluster's existing inference and RAG workloads running on `agx-orin` and `maynard-Z170N-Gaming-5`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from the network instead of a local disk. Essential for diskless nodes like `worker-01`. |
| **RAM** | Random Access Memory — volatile memory. A diskless node runs entirely from RAM; all state is lost on reboot. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard. SeaweedFS provides an S3-compatible layer. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents before generating a response. Used elsewhere in the cluster (`raphael-rag` on `agx-orin`). |
| **Drift** | The divergence between *defined* state (what the operator intends) and *detected* state (what the machine actually shows). Drift signals misconfiguration or unreachable nodes. |
| **FQDN** | Fully Qualified Domain Name — a complete domain name like `worker-01.lab.local` that uniquely identifies a node on the network. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Services are defined as `.service` unit files. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files, with S3-compatible API support. |
| **Telemetry** | Automated collection of metrics and state data from nodes, used here by `telemetry_payload.py` to build

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:48 AM EST.*
