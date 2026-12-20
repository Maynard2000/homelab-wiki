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

All hardware specs are templated via `${INVENTORY.worker-01.*}` variables, resolved at runtime from `~/homelab-iac/inventory.json`. This means the node's exact hardware model, RAM, OS image, init system, and Docker availability are **not hardcoded** in the profile — they live in the inventory and are injected at render time.

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

The node's network identity is also fully templated:

| Field | Source Variable |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has **not yet been onboarded** into the active infrastructure management pipeline. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which carry `registered: true` and have confirmed detected states.

### Role Roadmap

| Phase | Roles |
|---|---|
| Defined (intent) | diskless-alpine-worker |
| Detected (runtime) | *(none — unreachable)* |
| Future (planned) | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When services are eventually added, they will follow the same schema used by other nodes — specifying `name`, `port`, `unit`, and `state`.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The root filesystem is either an NFS mount, an initramfs overlay, or a tmpfs — all ephemeral. No systemd units or Docker containers are currently configured.

### Telemetry & Discovery

The telemetry pipeline in `lab-runner/telemetry_payload.py` processes `worker-01` through its `build_topology_json()` function. Because the node is unreachable, discovery returns no runtime data. The pipeline's `_merged_meta()` function applies defaults:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

This ensures the node still appears in topology output with a generic badge rather than being silently dropped.

### Drift Resolution

To clear the current drift (`defined: active` vs. `detected: unreachable`), the node must:

1. **Boot successfully** via PXE into Alpine Linux.
2. **Become reachable** on the network (SSH, ICMP, or discovery probe).
3. **Report its role** so `detected` aligns with `defined`.

Once reachable, the discovery pipeline will populate `roles.detected` and `services.detected`, and the `drift` field should resolve to `none`.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, expect new entries in `services.defined` with a SeaweedFS volume server unit, a dedicated port, and a `state: enabled` directive — following the same pattern as `qdrant.service` on `agx-orin` or `llama-server.service` on `maynard-Z170N-Gaming-5`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **SSH** | Secure Shell — the encrypted protocol used to remotely log into and manage a machine over the network. |
| **Drift** | A mismatch between what the operator *intends* (`defined`) and what the machine *actually reports* (`detected`). Drift signals misconfiguration, downtime, or unmanaged changes. |
| **Diskless** | A node with no local storage for the OS; it boots entirely from the network and runs in RAM. Rebooting wipes all state. |
| **SeaweedFS** | An open-source distributed object store that provides an S3-compatible API. A `seaweedfs-volume` node would store data chunks across the cluster for redundancy and scale. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry-standard interface for storing and retrieving files via HTTP. |
| **Init system** | The first process (PID 1) that starts on boot and manages all other services. Common options include `systemd`, `OpenRC` (used by Alpine), and `runit`. |
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot — ideal for diskless nodes that need scratch space. |
| **NFS** | Network File System — a protocol that lets a machine mount a directory from a remote server as if it were local storage. |
| **IaC** | Infrastructure as Code — the practice of defining and managing infrastructure (servers, networks, services) through machine-readable config files rather than manual setup. |
| **Telemetry** | Automated collection of data from running systems — in this case, node reachability, running services, and loaded models — used to detect drift and build topology maps. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:42 AM EST.*
