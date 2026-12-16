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

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

The node is **not yet registered** (`registered: false`), meaning it has not completed the onboarding handshake with the cluster's discovery and telemetry pipeline.

### Endpoint

Network identity is also fully templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` drives drift reporting.

### Services

No services are defined, detected, or planned in the current manifest:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This is consistent with a diskless worker — it is a raw compute slot, not a service host. When workloads are assigned, they will appear here with `name`, `port`, `unit`, and `state` fields, following the same schema used by other nodes (e.g., `agx-orin`'s `qdrant`, `raphael-rag`, and `llama-server` entries).

---

## Deployment & Wiring

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` to any node without explicit metadata. It also merges `expected_services` from the node's `services.defined` list into the telemetry payload. Since `worker-01` has an empty services list, its telemetry entry will carry no expected services — a signal to the topology builder that this node is idle or unprovisioned.

The `build_topology_json()` function reads `inventory.json`, iterates all nodes, and collects live telemetry if the `live` flag is set. Because `worker-01` is currently unreachable, it will appear in the topology with no runtime data.

### Bringing the Node Online

To resolve the drift and bring `worker-01` into alignment:

1. **Network boot** — Ensure PXE/DHCP is configured so the node can fetch its Alpine Linux image and reach the cluster network.
2. **Inventory registration** — Populate `inventory.json` with the node's actual IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability. Set `registered: true` in `profile_infra.yaml`.
3. **Discovery scan** — Run the discovery pipeline so `detected` fields populate. The node should report its role badge and any running services.
4. **Drift check** — After discovery, `drift` should resolve to `none` if detected state matches defined state.

### Ports & systemd

No ports or systemd units are currently assigned. When services are added (e.g., a seaweedfs volume agent), they will follow the homelab convention:

- **systemd unit** named `<service>.service`, set to `enabled` state.
- **Port** declared in the `services.defined` list for firewall and discovery alignment.
- **State** tracked in both `defined` (intent) and `detected` (runtime) to catch drift automatically.

### Playbooks & IaC

All configuration flows through `~/homelab-iac/`. The `profile_infra.yaml` manifest is the single source of truth for node intent. Changes to `worker-01`'s role, services, or status are made here and propagated via Ansible playbooks or the telemetry pipeline. The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) records when the last full snapshot was taken.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a specific machine (e.g., `worker-01.homelab.local`). |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files rather than manual setup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage systems. |
| **SSH** | Secure Shell — a protocol for encrypted remote login to a machine. |
| **RAM** | Random Access Memory — volatile memory; data is lost on power-off, which suits diskless ephemeral nodes. |
| **Drift** | The gap between what a node *should* be (defined) and what it *actually is* (detected). |
| **systemd** | The init system and service manager used by most modern Linux distributions; controls which services start at boot. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across multiple machines. |
| **Telemetry** | Automated collection of runtime data (status, services, models) from nodes for monitoring and topology mapping. |
| **SeaweedFS** | An open-source distributed object store designed for handling large amounts of small files with S3 compatibility. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:43 PM EST.*
