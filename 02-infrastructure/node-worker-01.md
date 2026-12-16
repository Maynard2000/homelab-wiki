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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — the YAML declares *what* a node needs, while `inventory.json` supplies *where* and *how much*.

| Spec | Source Template |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field likely resolves to an Alpine Linux netboot image. The init system and Docker fields are declared but not yet observed at runtime (detected roles and services are both empty).

### Endpoint

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`), meaning it has not yet completed the cluster onboarding handshake. Registration is the gate that allows discovery agents to poll the node and populate `detected` state.

### Services

No services are defined, detected, or planned at the service level. The `future` role `seaweedfs-volume` implies that when the node is brought online, it will likely run a SeaweedFS volume server — a lightweight, S3-compatible distributed object store. That service definition would be added to `services.defined` in `profile_infra.yaml` once the role is activated.

### Role Lifecycle

| Stage | Roles |
|---|---|
| Defined (intent) | diskless-alpine-worker |
| Detected (runtime) | *(none — unreachable)* |
| Future (planned) | seaweedfs-volume |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` mismatches trigger drift alerts.

---

## Deployment & Wiring

### Bringing the Node Online

Since `worker-01` is currently unreachable and unregistered, the bring-up sequence follows the cluster's standard path:

1. **Network boot** — PXE or iPXE boot loads the Alpine Linux netboot kernel and initramfs into RAM.
2. **Inventory registration** — set `registered: true` in `profile_infra.yaml` (or via the inventory tooling) so discovery agents begin polling.
3. **Endpoint validation** — confirm SSH reachability on the declared `${INVENTORY.worker-01.ssh_port}`.
4. **Role assignment** — the `diskless-alpine-worker` role is already defined; no additional role binding is needed at boot.
5. **Service deployment** — currently none. When `seaweedfs-volume` is activated, a corresponding service entry (name, port, unit, state) will be added to the node's `services.defined` block.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) will clear once the node boots and the discovery agent successfully polls it. The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and merges it with live telemetry. Until then, the node appears in topology reports with a `WORKER` role badge and an empty `expected_services` list.

### Ports & systemd

No ports or systemd units are declared for this node. When services are added, they will follow the cluster convention: each service gets a `name`, `port`, `unit` (systemd unit file), and `state` (`enabled` or `on-demand`). The `unit` field maps directly to a `systemctl` target — for example, `qdrant.service` on `agx-orin` or `llama-server.service` on `maynard-Z170N-Gaming-5`.

### Playbooks & Automation

The node's configuration is managed through the `~/homelab-iac` repository. Changes to `profile_infra.yaml` or `inventory.json` are the source of truth. Ansible playbooks (if used) would target the node by its FQDN or IP from the inventory. The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) reflects the last time the full inventory was captured.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution. |
| **systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start. |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what is actually observed at runtime (`detected`). |
| **Diskless** | A node with no local storage for the OS; it boots into RAM over the network and discards state on reboot. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with S3-compatible object storage. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files rather than manual setup. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three characters (e.g., OS, RAM, CPU). |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:14 PM EST.*
