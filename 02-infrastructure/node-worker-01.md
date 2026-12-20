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

All hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details are resolved at deploy time from `inventory.json`. The known attributes are:

| Attribute | Value / Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` (Alpine Linux) |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the init system and Docker availability are critical to determine whether the node can run containerised workloads or is limited to bare-process execution.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The `registered: false` flag means the node has **not yet been onboarded** into the active discovery and management pipeline. This is the root cause of the `unreachable` detected status — the control plane does not know how to reach it, or it is powered off and awaiting provisioning.

### Role Roadmap

| Phase | Role | Description |
|---|---|---|
| Defined | `diskless-alpine-worker` | Stateless compute node |
| Detected | *(none)* | No runtime observation yet |
| Future | `seaweedfs-volume` | Distributed object storage |

The planned `seaweedfs-volume` role would transform worker-01 from a generic compute resource into a **SeaweedFS volume server**, contributing distributed, S3-compatible object storage to the cluster. This is a natural fit for a diskless node if paired with remote or network-attached storage backends.

### Telemetry Defaults

When `telemetry_payload.py` processes a node with no explicit metadata, it applies:

```python
default(host, {
    "role_badge": "WORKER",
    "purpose": "Cluster node.",
    "expected_services": []
})
```

This default badge (`WORKER`) and purpose (`"Cluster node."`) are what the topology JSON will show for worker-01 until richer metadata is authored. The script also iterates over any `services.defined` entries to build an `expected_services` list — currently empty for this node.

---

## Deployment & Wiring

### Bringing the Node Online

Since `registered: false` and `drift: present`, the immediate operational task is to **register and reach** worker-01. Steps based on the cluster's conventions:

1. **Network boot provisioning** — Ensure PXE/DHCP serves the Alpine diskless image to worker-01's MAC address. The node must obtain an IP and reach the management network.
2. **Inventory registration** — Update `inventory.json` with the node's actual IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability. This resolves all `${INVENTORY.worker-01.*}` template variables in `profile_infra.yaml`.
3. **Set `registered: true`** — Flip the flag in `profile_infra.yaml` once the node is reachable and verified.
4. **Discovery validation** — Run the discovery pipeline to confirm the node's detected state aligns with its defined state, clearing drift.

### Service Deployment (Future)

When the `seaweedfs-volume` role is activated, services will be defined in `profile_infra.yaml` under `worker-01.services.defined` with:

- **Service name** (e.g., `seaweedfs`)
- **Port** (SeaweedFS volume server default: `8080`)
- **Unit** (e.g., `seaweedfs-volume.service`)
- **State** (`enabled`)

These follow the same pattern used by other cluster nodes — for example, `agx-orin` defines `qdrant` on port `6333`, `raphael-rag` on port `8002`, and `llama-server` on port `8080`, each as a systemd unit with `state: enabled`.

### Port Summary

| Service | Port | Status |
|---|---|---|
| *(none currently)* | — | — |
| seaweedfs (future) | TBD | Planned |

No ports are currently open or defined. All future port assignments should be tracked here and in `profile_infra.yaml` to prevent conflicts across the cluster.

### Drift Resolution Checklist

- [ ] Node powered on and PXE-booted
- [ ] IP address confirmed and recorded in `inventory.json`
- [ ] SSH connectivity verified
- [ ] `registered` flag set to `true`
- [ ] Discovery pipeline run — detected state matches defined
- [ ] Drift status changes from `present` to `none`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. Essential for diskless nodes like worker-01. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. SeaweedFS provides an S3-compatible layer. |
| **SSH** | Secure Shell — a protocol for encrypted remote login to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`). |
| **Drift** | A mismatch between what the operator *defined* (intent) and what the machine *actually* shows (reality). Drift signals misconfiguration or unreachable nodes. |
| **SeaweedFS** | An open-source distributed file system optimized for small files, offering S3-compatible object storage. Planned as worker-01's future role. |
| **RAM** | Random Access Memory — volatile memory. A diskless node runs entirely from RAM; all state is lost on reboot. |
| **System

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:03 PM EST.*
