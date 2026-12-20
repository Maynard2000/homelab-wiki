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

All hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at runtime from `inventory.json`. This is standard practice for diskless nodes whose hardware may vary across boots or physical units.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

The node's network identity is also templated:

- **Address:** `${INVENTORY.worker-01.ip}`
- **SSH port:** `${INVENTORY.worker-01.ssh_port}`
- **FQDN:** `${INVENTORY.worker-01.fqdn}`

### Registration State

`registered: false` — the node is declared in `profile_infra.yaml` but has not been confirmed as registered in the live inventory. This aligns with its `unreachable` detected status.

### Roles

| Phase | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed, S3-compatible object storage to the cluster.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This contrasts with nodes like `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server`). Worker-01 is a blank slate.

---

## Deployment & Wiring

### Telemetry & Discovery

The telemetry pipeline in `lab-runner/telemetry_payload.py` processes worker-01 through the `build_topology_json()` function. Because the node has no explicit metadata beyond its role badge, it receives the default treatment:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

The function then iterates over any `services.defined` entries to build an `expected_services` list. Since worker-01's services array is empty, no service targets are appended. The node appears in topology output with zero expected services — a clean but empty entry.

### Drift Detection

Drift is computed by comparing `defined` vs. `detected` states. For worker-01:

- **Defined status:** `active` (operator intent)
- **Detected status:** `unreachable` (discovery result)
- **Drift:** `present`

The node is declared active but cannot be reached. This could indicate the node is powered off, network-unreachable, or not yet provisioned. The `future: active` status confirms the operator's intent is for this node to eventually be online and operational.

### Bringing Worker-01 Online

To resolve drift and activate the node:

1. **Network boot provisioning** — ensure PXE/DHCP infrastructure is serving the Alpine diskless image to worker-01's MAC address.
2. **Inventory registration** — populate `${INVENTORY.worker-01.*}` variables in `inventory.json` with concrete values (IP, SSH port, FQDN, hardware specs).
3. **Discovery confirmation** — run the discovery pipeline to flip `detected` status from `unreachable` to `active` and populate `roles.detected` with `diskless-alpine-worker`.
4. **Service deployment** — when ready, add service definitions to `services.defined` in `profile_infra.yaml` (e.g., SeaweedFS volume server with its port and systemd unit).

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node would run a SeaweedFS volume server process. This would require:

- A systemd unit (e.g., `seaweedfs-volume.service`) added to `services.defined`
- A port definition for the volume server (typically `8080` for volume, `9333` for master)
- Network-accessible ephemeral or remote storage for volume data

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a compatibility standard. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `worker-01.lab.local`). |
| **Drift** | The divergence between operator-defined intent (`defined`) and machine-observed reality (`detected`). |
| **SeaweedFS** | An open-source distributed object storage system designed for billions of files, offering S3-compatible APIs. |
| **Diskless** | A node with no local storage for the OS; it boots and runs entirely from RAM, fetching its image over the network. |
| **RAM** | Random Access Memory — volatile, high-speed memory; data is lost on power-off. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages services via `.service` unit files. |
| **Topology** | The structural map of all nodes, their roles, services, and connectivity in the cluster. |
| **Telemetry** | Automated collection and reporting of runtime data (status, services, models) from cluster nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:46 AM EST.*
