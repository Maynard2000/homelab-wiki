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

All hardware specs are templated via `${INVENTORY.worker-01.*}` variables, resolved at render time from `~/homelab-iac/inventory.json`. This means the node's physical specs (model, RAM, OS, init system, Docker availability) are not hardcoded in the profile but pulled from a central inventory source.

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

- **Address:** `${INVENTORY.worker-01.ip}`
- **SSH port:** `${INVENTORY.worker-01.ssh_port}`
- **FQDN:** `${INVENTORY.worker-01.fqdn}`

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been formally onboarded into the IaC management loop — it exists in the profile as a planned or partially-provisioned entry, but discovery and configuration management have not been activated for it.

### Roles

| Phase | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the profile's `state_semantics` block. It represents planned work — a SeaweedFS volume server that would provide distributed, S3-compatible object storage across the cluster.

### Services

No services are defined, detected, or planned in the current profile. The `services` block is empty across all three states (`defined`, `detected`, `future`). This contrasts with nodes like `agx-orin` (which runs qdrant, raphael-rag, and llama-server) or `maynard-Z170N-Gaming-5` (which runs llama-server). Worker-01 is intentionally blank — a clean slate awaiting workload assignment.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, worker-01 relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The root filesystem is mounted as a tmpfs or overlay, meaning all writes are ephemeral. Configuration persistence, if needed, must come from remote sources (NFS, network-config injection, or cloud-init equivalents).

### Telemetry Integration

The telemetry pipeline in `lab-runner/telemetry_payload.py` processes worker-01 through `_merged_meta()`. Because the node has no explicit metadata beyond its role badge, the pipeline applies defaults:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

The `build_topology_json()` function reads `inventory.json`, merges metadata, and optionally collects live telemetry. Since worker-01 is `registered: false` and `detected: unreachable`, it will appear in topology output with no live data — only its static profile entry.

### Drift Resolution

Drift is currently `present` because the defined state says `active` but the detected state says `unreachable`. To resolve:

1. **Verify network boot** — confirm PXE/DHCP is serving the correct Alpine image to worker-01's MAC address.
2. **Check SSH reachability** — ensure the IP and SSH port from inventory are correct and the node is powered on.
3. **Re-run discovery** — once reachable, the discovery pipeline should detect the `diskless-alpine-worker` role and update `detected` to match `defined`, clearing drift.
4. **Register the node** — flip `registered: true` in `profile_infra.yaml` once the node is stable and under management.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, worker-01 will need:

- A SeaweedFS volume server binary or container
- Configuration pointing to the cluster's SeaweedFS master servers
- Network-exposed volume ports (typically 8080 for volume, 9333 for master — though master runs elsewhere)
- A systemd unit or init script to start the volume server on boot

Since the node is diskless, the SeaweedFS volume data directory must be backed by remote or ephemeral storage. This is a design tension: SeaweedFS volumes are inherently disk-oriented, so the diskless constraint may require a dedicated data disk or network-attached storage for the volume role to function meaningfully.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads its OS image via DHCP/TFTP at power-on. |
| **IaC** | Infrastructure as Code — the practice of defining and managing infrastructure (servers, networks, services) through machine-readable config files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including both the hostname and the domain (e.g., `worker-01.lab.local`). |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry-standard interface for storing and retrieving data objects over HTTP. SeaweedFS provides an S3-compatible layer. |
| **Drift** | A mismatch between the *defined* (intended) state of a system and its *detected* (actual observed) state. Drift signals that something has changed or is misconfigured. |
| **Tmpfs** | Temporary filesystem — a RAM-backed filesystem. Data stored here is fast but lost on reboot, ideal for diskless nodes. |
| **SeaweedFS** | An open-source distributed storage system designed for storing large amounts of small files. It provides S3-compatible APIs and horizontal scalability. |
| **Telemetry** | Automated collection and reporting of metrics or state from remote systems — in this case, node health, service status, and

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:51 PM EST.*
