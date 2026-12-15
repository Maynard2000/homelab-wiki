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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` DRY — a single source of truth for IP addresses, RAM, OS image, init system, and Docker availability.

| Spec | Source Template |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (runtime) | *(none — unreachable)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current obligation.

### Services

No services are defined, detected, or planned at the node level. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This contrasts with nodes like `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server` on port 8080).

---

## Deployment & Wiring

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been onboarded into the active discovery and management pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which carry `registered: true`.

### Drift & Unreachability

The node's `status.detected` is `unreachable` while `status.defined` is `active`. This drift is expected for a node that is either:

- Not yet powered on or network-connected, or
- Registered in intent but not yet PXE-booted into the cluster.

The telemetry pipeline (`lab-runner/telemetry_payload.py`) will pick up `worker-01` once it becomes reachable. The script's `_merged_meta()` function reads `inventory.json`, resolves each node's role badge and expected services, and folds them into the topology JSON. Until the node responds, it will appear in telemetry with its default metadata: `role_badge: "WORKER"`, `purpose: "Cluster node."`, and an empty `expected_services` list.

### Bringing the Node Online

To resolve drift and bring `worker-01` into alignment:

1. **Fill inventory values** — Ensure `~/homelab-iac/inventory.json` contains concrete entries for `worker-01.ip`, `worker-01.ssh_port`, `worker-01.fqdn`, `worker-01.hardware`, `worker-01.ram_gb`, `worker-01.os`, `worker-01.init`, and `worker-01.docker`.
2. **Network boot** — Configure PXE/DHCP to serve the Alpine Linux diskless image to the node's MAC address.
3. **Set `registered: true`** — Once the node boots and is reachable, flip the registration flag in `profile_infra.yaml`.
4. **Verify discovery** — Run the telemetry collector with `live=True` to confirm the node appears in topology output with its `diskless-alpine-worker` role detected.
5. **Future: SeaweedFS** — When ready to activate the `seaweedfs-volume` role, define the corresponding service entry (name, port, unit, state) under `services.defined` and deploy the SeaweedFS volume server.

### No Ports or systemd Units Currently

Because no services are defined, there are no port mappings or systemd unit files to manage on this node. All wiring is deferred until a workload role is activated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means any system that speaks the same HTTP API for storing and retrieving objects. |
| **DRY** | Don't Repeat Yourself — a design principle meaning each piece of knowledge should have a single authoritative source. The `${INVENTORY.*}` templates achieve this. |
| **Drift** | The gap between *defined* intent (what the operator wants) and *detected* reality (what the machine actually shows). Drift triggers investigation. |
| **Diskless** | A machine with no local storage for the OS. It boots into RAM over the network and discards everything on reboot. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files. Its volume server provides an S3-compatible interface. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), as opposed to a bare hostname. |
| **systemd** | The init system and service manager used by most modern Linux distributions. It starts, stops, and monitors services via unit files. |
| **Telemetry** | Automated collection of runtime data (uptime, services, roles) from cluster nodes, used for dashboards and drift detection. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files rather than manual setup. The homelab uses `profile_infra.yaml` + `inventory.json` for this. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:03 AM EST.*
