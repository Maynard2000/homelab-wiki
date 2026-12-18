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

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime.

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hard-coding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a SeaweedFS volume server that would add distributed, S3-compatible object storage to the cluster.

### Services

No services are defined, detected, or planned in the current manifest:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This is consistent with the diskless-worker pattern: the node is a blank slate that accepts workloads on demand rather than running persistent daemons.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management plane. To bring it online, the standard procedure involves:

1. **Network boot provisioning** — PXE/DHCP configuration to deliver the Alpine Linux diskless image.
2. **Inventory entry** — populate `~/homelab-iac/inventory.json` with the node's IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
3. **Profile render** — run the IaC pipeline to expand `${INVENTORY.worker-01.*}` templates into `profile_infra.yaml`.
4. **Discovery validation** — confirm the telemetry collector (`lab-runner/telemetry_payload.py`) can reach the node and observe its role badge.

### Telemetry & Drift Detection

The telemetry pipeline in `lab-runner/telemetry_payload.py` reads `inventory.json`, collects live telemetry from reachable nodes, and compares detected state against defined state. For `worker-01`, the current drift signal (`drift: present`) fires because:

- **Defined** status is `active` (operator intent says it should be running).
- **Detected** status is `unreachable` (discovery cannot confirm it is alive).

Once the node is powered on and network-reachable, the next telemetry cycle should flip `detected` to `active` and clear drift.

### Planned Service: SeaweedFS Volume Server

When the `seaweedfs-volume` future role is activated, the node will run a SeaweedFS volume server process. This would involve:

- A systemd unit (e.g., `seaweedfs-volume.service`) managing the volume server daemon.
- Port exposure for SeaweedFS data and HTTP APIs.
- Integration with the cluster's distributed storage topology.

No ports or units are defined yet — this remains in the planning phase.

### Cluster Context

`worker-01` sits alongside other cluster nodes:

| Node | Role | Status |
|---|---|---|
| `agx-orin` | edge-ai-worker | unreachable |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | active |
| `orin-nano` | *(see profile)* | *(see profile)* |
| `worker-01` | diskless-alpine-worker | unreachable |

The cluster currently has one fully healthy node (`maynard-Z170N-Gaming-5`, running `qwen2.5-coder-7b` on port 8080). Bringing `worker-01` online would add elastic compute capacity and, eventually, distributed storage via SeaweedFS.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing and retrieving objects. |
| **IaC** | Infrastructure as Code — the practice of declaring server configs, network rules, and service definitions in version-controlled files (like YAML or JSON) rather than clicking through GUIs. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, e.g., `worker-01.homelab.local`, as opposed to a short hostname. |
| **Drift** | The gap between what the operator *intends* a system to look like (defined state) and what it *actually* looks like (detected state). Drift signals misconfiguration, downtime, or unmanaged changes. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files. It provides an S3-compatible API and scales horizontally by adding volume servers. |
| **RAM disk / diskless** | A machine that runs entirely from memory with no local hard drive or SSD. All persistent data lives elsewhere (network storage, remote databases). Rebooting wipes local state. |
| **systemd** | The init system and service manager used by most modern Linux distributions. It starts, stops, and monitors daemons via unit files (e.g., `seaweedfs-volume.service`). |
| **Telemetry** | Automated collection of runtime data (uptime, running services, loaded models) from cluster nodes, used for monitoring and drift detection. |
| **Schema version** | A version

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:50 AM EST.*
