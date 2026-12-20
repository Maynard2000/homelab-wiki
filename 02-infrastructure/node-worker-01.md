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

Hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at deploy time from the central `inventory.json`. This is standard practice for diskless nodes whose hardware may change between re-provisions.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is also templated:

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the formal onboarding handshake with the cluster's discovery and telemetry systems. Contrast this with `maynard-Z170N-Gaming-5` and `orin-nano`, which are both `registered: true`.

### Services

No services are defined, detected, or planned at the service level. The `future` role `seaweedfs-volume` implies that when the node is brought online, it will likely run a **SeaweedFS volume server** process — a distributed, S3-compatible object store — but no port, unit name, or state has been specified yet.

### Telemetry Defaults

When `telemetry_payload.py` processes a node without explicit metadata, it applies:

- **Role badge:** `WORKER`
- **Purpose:** `"Cluster node."`
- **Expected services:** `[]` (empty list)

The script then iterates over any `services.defined` entries, extracting unit names or service names to build the expected-services list. Since worker-01 has an empty services array, its expected-services list remains empty — no false positives are generated.

---

## Deployment & Wiring

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) indicates the node is either powered off, network-disconnected, or not yet PXE-booted. To resolve drift:

1. **Power on / PXE boot** the node so it reaches the network.
2. **Verify SSH reachability** on the templated port (`${INVENTORY.worker-01.ssh_port}`).
3. **Confirm discovery** picks up the node — the `detected` status should flip to `active` and the `detected` role should populate with `diskless-alpine-worker`.

### Registration

Once reachable, set `registered: true` in `profile_infra.yaml` to formally onboard the node. This enables telemetry collection and topology reporting via `build_topology_json()`.

### Future Service Wiring (SeaweedFS)

When the `seaweedfs-volume` role is activated, the following will need to be added to the node's YAML block:

- A `services.defined` entry with `name`, `port`, `unit`, and `state`.
- A corresponding systemd unit (e.g., `seaweedfs-volume.service`) enabled on the node.
- Firewall rules to expose the volume server port to cluster peers.

No ports or systemd units are currently defined, so no wiring exists today.

### Cluster Context

For reference, here is how worker-01 fits alongside other cluster nodes:

| Node | Role | Status |
|---|---|---|
| `agx-orin` | edge-ai-worker | unreachable |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | active |
| `orin-nano` | *(registered)* | *(see inventory)* |
| `worker-01` | diskless-alpine-worker | unreachable |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image over Ethernet at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing and retrieving files. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, e.g., `worker-01.lab.local`, as opposed to a short hostname. |
| **Drift** | The gap between what the operator *intends* (defined state) and what the machine *actually shows* (detected state). Drift means something has changed or hasn't been set up yet. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with an S3-compatible API. Used here as a planned future role for worker-01. |
| **Telemetry** | Automated collection of data from machines — in this case, status, roles, and service states — sent to a central pipeline for monitoring and topology mapping. |
| **Systemd unit** | A service definition file managed by `systemd`, Linux's init system. Units declare what program to run, when to start it, and its dependencies. |
| **IaC** | Infrastructure as Code — managing servers and networks through declarative config files (like YAML) instead of manual setup. |
| **RAM disk / stateless** | A machine that stores its OS and working data only in volatile memory (RAM). When it powers off, everything is wiped — no persistent state survives a reboot. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:31 AM EST.*
