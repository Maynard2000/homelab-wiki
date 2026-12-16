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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly into the manifest.

| Property | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field likely references a minimal Alpine Linux netboot image. The init system is expected to be OpenRC (Alpine's default), and Docker support is declared but no containers are currently defined.

### Endpoint & Network Identity

The node's network identity is fully templated:

- **Address:** `${INVENTORY.worker-01.ip}`
- **SSH port:** `${INVENTORY.worker-01.ssh_port}`
- **FQDN:** `${INVENTORY.worker-01.fqdn}`

These values are resolved from `inventory.json` at render time. The node is marked `registered: false`, meaning it has not yet been formally onboarded into the cluster's discovery or registration pipeline. This is consistent with its `unreachable` detected status — the cluster's telemetry collector cannot reach it.

### Roles

| State | Role | Notes |
|---|---|---|
| Defined | `diskless-alpine-worker` | Current intent |
| Detected | *(none)* | Not observed |
| Future | `seaweedfs-volume` | Planned expansion |

The `future` role of `seaweedfs-volume` signals a roadmap item: this node will eventually host SeaweedFS volume servers, providing distributed, S3-compatible object storage for the cluster. This would complement existing storage layers and give the homelab a scalable, replication-aware data plane.

### Services

No services are defined, detected, or planned at this time. The empty service lists (`defined: []`, `detected: []`, `future: []`) confirm this is a clean-slate compute node. When services are eventually assigned, they will follow the same pattern used across the cluster — a `name`, `port`, `unit` (systemd/OpenRC service file), and `state` (enabled/disabled) — as seen on `agx-orin` and `maynard-Z170N-Gaming-5`.

---

## Deployment & Wiring

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) reads `inventory.json`, merges node metadata, and builds a topology JSON. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

The telemetry collector attempts live SSH or HTTP probes against each node's endpoint. Since `worker-01` is currently unreachable, the collector records no detected state, which triggers the drift flag.

### Drift Resolution

Drift is present because the defined state says `active` but the detected state says `unreachable`. To resolve this:

1. **Verify network connectivity** — confirm the node is powered on, PXE-booted, and has a valid IP assignment from DHCP.
2. **Check SSH accessibility** — ensure `ssh_port` in `inventory.json` matches the node's actual listening port.
3. **Confirm registration** — flip `registered: true` in `profile_infra.yaml` once the node is reachable and validated.
4. **Re-run discovery** — trigger the telemetry collector to refresh detected state. Once the node responds, drift should clear.

### Service Bringup (Future)

When `worker-01` is brought online with services (e.g., SeaweedFS volumes), the standard service bringup SOP from `homelab-iac/docs/runbooks/service-bringup-sop.md` applies. This involves:

1. Defining the service in `profile_infra.yaml` under `worker-01.services.defined` with name, port, unit, and state.
2. Ensuring the corresponding unit file exists on the node (or is provisioned via the diskless init).
3. Enabling and starting the service.
4. Verifying detection via telemetry.

### Cluster Context

`worker-01` sits alongside other cluster nodes:

| Node | Role | Status |
|---|---|---|
| `agx-orin` | edge-ai-worker | unreachable |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | active |
| `orin-nano` | *(templated)* | *(templated)* |
| `worker-01` | diskless-alpine-worker | unreachable |

Only `maynard-Z170N-Gaming-5` is currently active and drift-free, running `llama-server` with the `qwen2.5-coder-7b` model on port 8080. The rest of the cluster is either unreachable or not yet fully provisioned.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from the network instead of a local disk. Essential for diskless nodes like `worker-01`. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. SeaweedFS provides an S3-compatible layer. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution. Used by telemetry to probe node health. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`). |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Drift signals misconfiguration or downtime. |
| **SeaweedFS** | An open-source distributed file system optimized for small files, offering S3-compatible object storage with horizontal scalability. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and diskless setups. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:41 AM EST.*
