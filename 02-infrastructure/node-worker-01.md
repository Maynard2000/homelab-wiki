# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine intended to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data-migration concerns.

The node currently runs **no defined services** (`services.defined: []`, `services.detected: []`). It is a bare compute resource, ready to accept workloads as the cluster's needs evolve. Its `future` role of `seaweedfs-volume` indicates a planned expansion into distributed object storage, which would give the cluster a horizontally-scalable S3-compatible layer.

### Current Status

| Field | Value |
|---|---|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | diskless-alpine-worker |

Defined and detected states are fully aligned — **no drift is present**. The node is reachable by discovery, and its runtime role matches the operator-authored intent. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's bare state.

---

## Configuration & Components

### Hardware

Hardware specs are templated via the inventory variable system (`${INVENTORY.worker-01.*}`), meaning the actual model, RAM, OS, init system, and Docker availability are resolved at profile-render time from `~/homelab-iac/inventory.json`. This keeps `profile_infra.yaml` portable across hardware revisions — swap the inventory values and the profile re-renders without edits.

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Source Variable |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Role(s) |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | `diskless-alpine-worker` |
| Future | `seaweedfs-volume` |

The defined and detected roles match exactly. The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml` — it represents planned work only.

### Services

All three service lists are empty:

- **Defined:** `[]` — no services are declared in the operator-authored intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no services are planned yet (the `seaweedfs-volume` role may eventually populate this).

Because no services are defined, the telemetry pipeline's service-merge logic (`_merged_meta()` in `telemetry_payload.py`) will find no `unit` or `name` entries to append to `expected_services`, leaving the node's service list clean.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. There is no local disk to partition, mount, or wear. The init system and Docker availability are declared via inventory variables, allowing the same profile to describe nodes with different boot mechanisms.

### Port & Service Exposure

Currently **no ports are exposed**. The node does not run `llama-server`, `qdrant`, `raphael-rag`, or any other service found on peer nodes like `agx-orin` (ports 6333, 8002, 8080) or `maynard-Z170N-Gaming-5` (port 8080). When services are eventually defined, they will follow the homelab convention:

- Each service gets a `name`, `port`, `unit` (systemd unit file), and `state` (`enabled` or `on-demand`).
- The `unit` field maps to a `systemd` service (e.g., `qdrant.service`).
- Ports are declared as strings in `profile_infra.yaml`.

### Systemd & Playbooks

No systemd units are currently defined for `worker-01`. The homelab's service bringup follows the **Service Bringup Standard Operating Procedure** (`homelab-iac/docs/runbooks/service-bringup-sop.md`), which governs how new services are declared, deployed, and verified. When `worker-01` receives its first service — likely tied to the `seaweedfs-volume` future role — it will be added to the `services.defined` block in `profile_infra.yaml` and deployed via the IaC repo (`~/homelab-iac`).

### Telemetry Integration

The node is registered (`registered: true`) and appears in the inventory snapshot (`2026-12-03T13:50:21Z`). The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects its status, assigns the default `WORKER` badge, and feeds it into `build_topology_json()` for cluster-wide topology rendering. Since `loaded_models` is empty, no model-loading telemetry is emitted for this node.

### Drift Monitoring

The `state_semantics` block in `profile_infra.yaml` defines drift as the delta between `defined` (operator intent) and `detected` (machine reality). For `worker-01`, drift is `none` — the node is doing exactly what the operator declared. This is the ideal state for a diskless node: what you boot is what you get, every time.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. A "S3-compatible" layer (like SeaweedFS) lets you store and retrieve files via the same HTTP API. |
| **IaC** | Infrastructure as Code — managing servers, networks, and services through version-controlled config files rather than manual setup. The homelab uses `profile_infra.yaml` as its IaC source of truth. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | The difference between what the operator *declared* a node should look like (`defined`) and what the node *actually* looks like (`detected`). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed file system that provides S3-compatible object storage. Listed as a `future` role for `worker-01`, meaning it's planned but not yet deployed. |
| **Telemetry** | Automated collection of runtime data (status, services, loaded models) from nodes, used for monitoring and

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:54 AM EST.*
