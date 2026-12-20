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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable and avoids hard-coding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has **not yet been onboarded** into the cluster's active management plane — it exists in the inventory as a planned or provisional entry but has not completed the registration handshake (e.g., joining a configuration-management scope, receiving SSH keys, or being added to an Ansible inventory group).

### Services

No services are defined, detected, or planned in the current profile. The `services` block is empty across all three states:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This contrasts with peer nodes like `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server` with `qwen2.5-coder-7b`). `worker-01` is intentionally blank — a clean slate.

### Role Roadmap

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals that this node is earmarked to become a **SeaweedFS volume server** — a distributed, S3-compatible object store. When activated, it would expose volume-server ports and run a `seaweedfs` systemd unit. Per the `state_semantics` in `profile_infra.yaml`, future roles are **excluded from drift calculations**, so this planned addition does not inflate the current drift metric.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM. Key considerations:

- **TFTP/HTTP boot server** must serve the Alpine netboot image and kernel.
- **DHCP** must assign an IP and point the node to the boot server.
- **No local persistence** — all state is ephemeral. Any configuration must be delivered via network (e.g., cloud-init, Ansible pull, or a config server).

### Ports & Services

Currently no ports are declared. When the `seaweedfs-volume` role is activated, expect new service entries in `profile_infra.yaml` with defined ports and systemd units. For reference, peer nodes use:

| Service | Port | Node |
|---|---|---|
| `llama-server` | `8080` | `maynard-Z170N-Gaming-5` |
| `qdrant` | `6333` | `agx-orin` |
| `raphael-rag` | `8002` | `agx-orin` |

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and merges it with live telemetry. For `worker-01`, the default payload assigns:

```python
{"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []}
```

Since the node is currently **unreachable**, discovery cannot confirm its runtime state. The `build_topology_json()` function reads `inventory.json` and overlays telemetry — until `worker-01` comes online, it will appear in the topology with no live data.

### Drift Resolution

Drift is present because `status.defined: active` but `status.detected: unreachable`. To resolve:

1. **Verify physical/network connectivity** — confirm the node is powered on and has network access.
2. **Complete registration** — set `registered: true` once the node is reachable and managed.
3. **Run discovery** — allow the telemetry pipeline to detect the node's actual state and update `status.detected`.
4. **Reconcile roles** — if the node is running with a different role than `diskless-alpine-worker`, update the defined profile or re-image the node.

### Playbooks & Automation

No Ansible playbooks or systemd units are currently associated with `worker-01` in the canonical files. When the node is brought online, expect:

- An Ansible inventory group entry for diskless workers.
- A bringup playbook following the **Service Bringup SOP** (`homelab-iac/docs/runbooks/service-bringup-sop.md`).
- A systemd unit for SeaweedFS when the `future` role is activated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **iPXE** | An open-source network boot firmware, an enhanced alternative to PXE. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol used during network boot to transfer small files like kernels. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed object stores. |
| **RAM** | Random-Access Memory — volatile, fast memory; data is lost on power-off. |
| **Drift** | A mismatch between the operator's *defined* intent and the machine's *detected

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:07 PM EST.*
