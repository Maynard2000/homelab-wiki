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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — no hardcoded IPs, hostnames, or RAM values in the profile itself.

| Property | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field will reference an Alpine Linux netboot image. The init system is expected to be OpenRC (Alpine's default), not systemd. Docker support is declared via the inventory template, suggesting container workloads are planned or available.

### Endpoint & Network Identity

The node's network identity is fully templated:

| Property | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The `registered: false` flag means this node has not yet completed cluster registration — it exists in the inventory definition but has not been formally onboarded. This is consistent with the `unreachable` detected status.

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | diskless-alpine-worker |
| Detected (observed) | *(none)* |
| Future (planned) | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. This means the current drift (`present`) is driven entirely by the gap between the defined `active` status and the detected `unreachable` state — not by the planned seaweedfs expansion.

### Services

The node has **no services** in any category:

- `services.defined: []`
- `services.detected: []`
- `services.future: []`

This is by design. A diskless worker node is a blank slate — it provides raw compute capacity without pre-assigned daemons. When workloads are assigned, they will be declared in `profile_infra.yaml` under the `services.defined` block with the standard schema: `name`, `port`, `unit`, and `state`.

---

## Deployment & Wiring

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose string `"Cluster node."` for any node not otherwise described. The `build_topology_json()` function reads `inventory.json`, merges metadata, and optionally collects live telemetry. Since `worker-01` is currently unreachable, it will appear in topology output with no live telemetry data — only its inventory-declared metadata.

The telemetry collector also merges `expected_services` from the node's `services.defined` list. For `worker-01`, this list is empty, so no service-level health checks will be attempted.

### Bringing the Node Online

To resolve the current drift and bring `worker-01` into alignment:

1. **Network boot** — Ensure PXE/DHCP infrastructure is serving the Alpine netboot image to the node's MAC address.
2. **Registration** — Set `registered: true` in the node's profile once the node is reachable and verified.
3. **Inventory values** — Populate `${INVENTORY.worker-01.*}` fields in `~/homelab-iac/inventory.json` with actual hardware specs, IP, SSH port, and FQDN.
4. **Discovery refresh** — Run the discovery process to update `detected` fields. The `drift` field should resolve to `none` once defined and detected states align.

### Cluster Context

`worker-01` sits alongside other cluster nodes with distinct roles:

| Node | Role | Status |
|---|---|---|
| `agx-orin` | edge-ai-worker | unreachable |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | active |
| `orin-nano` | *(per inventory)* | *(per inventory)* |
| `worker-01` | diskless-alpine-worker | unreachable |

The cluster follows a tiered architecture: `maynard-Z170N-Gaming-5` handles tier-1 fast inference (running `qwen2.5-coder-7b` on port 8080), while `agx-orin` handles tier-2 deep strategy work (running Qdrant, Raphael-RAG, and llama-server). `worker-01` is positioned as elastic capacity — a node that can absorb general-purpose workloads or, in its future seaweedfs role, provide distributed storage.

### No Systemd Units or Playbooks

Since `worker-01` has no defined services, there are no systemd unit files, Ansible playbooks, or port mappings to document for this node at present. When services are assigned, they will follow the cluster convention: each service gets a `name`, a `port`, a `unit` (systemd unit file), and a `state` (`enabled` or `on-demand`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a machine (e.g., `worker-01.homelab.local`), as opposed to just the hostname. |
| **S3** | Simple Storage Service — Amazon's object storage API, which has become the de facto standard for distributed object storage. SeaweedFS provides an S3-compatible layer. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large amounts of small files. It provides S3-compatible object storage and is planned as a future role for this node. |
| **Drift** | The difference between what the operator *intends* (defined state) and what the machine *actually shows* (detected

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:10 AM EST.*
