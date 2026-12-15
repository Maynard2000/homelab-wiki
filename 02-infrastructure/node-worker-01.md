# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — the YAML declares *what* a node has, while `inventory.json` supplies *which specific hardware* fills those slots.

| Spec Key | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the `os` field will reference an Alpine Linux netboot image. The `init` field likely points to `busybox` init or `openrc`, consistent with Alpine's minimal design. Docker availability is declared but no containers are currently defined.

### Endpoint & Network Identity

The node's network identity is fully templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The `registered: false` flag means this node has **not yet been onboarded** into the live discovery/telemetry pipeline. It exists in the IaC profile as a declaration of intent but is not yet visible to the monitoring stack.

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (observed) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The `diskless-alpine-worker` role is the current mandate: a lightweight, ephemeral compute node. The `seaweedfs-volume` future role signals a planned transition into **SeaweedFS** — a distributed, S3-compatible object store. When activated, this node would host SeaweedFS volume servers, contributing disk capacity (likely via attached or network-mounted storage) to the cluster's object-storage tier.

### Services

No services are defined, detected, or planned at this time. The empty `services.defined`, `services.detected`, and `services.future` arrays confirm this is a blank-slate node. Compare this with `agx-orin`, which runs `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080).

---

## Deployment & Wiring

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) builds a topology JSON from `inventory.json`. Each node's metadata is merged via `_merged_meta()`, which reads `expected_services` from the node's `services.defined` list. For `worker-01`, this produces an empty service list — the node contributes topology presence but no service endpoints.

Because `registered: false`, the node is excluded from live telemetry collection. The `build_topology_json()` function will include it in the static topology but will not attempt live health checks or service probing.

### Drift Resolution

Drift is currently `present` because the defined state says `active` while the detected state says `unreachable`. This is expected for an unregistered node — discovery cannot reach it. To resolve drift:

1. **Register the node** — set `registered: true` in `profile_infra.yaml` once the node is physically deployed and network-reachable.
2. **Populate `inventory.json`** — fill in the `${INVENTORY.worker-01.*}` template variables with actual IP, SSH port, FQDN, hardware model, RAM, OS, init, and Docker values.
3. **Verify discovery** — run the telemetry collector in live mode (`build_topology_json(live=True)`) and confirm the node transitions from `unreachable` to `active`.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container
- Network-attached or ephemeral storage for volume data
- A systemd unit (or equivalent) to manage the volume server process
- Port declarations added to `services.defined` in `profile_infra.yaml`

This would follow the same pattern used by other cluster nodes — define the service in the profile, deploy via the IaC pipeline, and let discovery confirm the detected state matches.

### Comparison with Cluster Peers

| Node | Role | Services | Drift |
|---|---|---|---|
| `agx-orin` | edge-ai-worker | 3 (qdrant, rag, llama) | present |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | 1 (llama-server) | none |
| `worker-01` | diskless-alpine-worker | 0 | present |

`worker-01` is the lightest node in the cluster by design — no services, no models, no persistent state. It exists as a flexible compute slot ready to be shaped by future cluster needs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files instead of manual setup. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a specific machine (e.g., `worker-01.homelab.local`). |
| **Drift** | A mismatch between what the config *says* should be running and what is *actually* observed on the machine. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage systems. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed object store that is S3-compatible. |
| **RAM** | Random Access Memory — volatile memory; data is lost on reboot, which suits diskless/ephemeral designs. |
| **Systemd** | The init system and service manager used by most modern Linux distributions to

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:35 AM EST.*
