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

Hardware specs are templated via the inventory system, pulling from `inventory.json` at runtime:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

This templating approach means the physical hardware can be swapped without editing `profile_infra.yaml` — only the inventory JSON needs updating. The node is expected to run **Alpine Linux**, a security-oriented, lightweight distribution ideal for diskless deployments.

### Endpoint

| Field | Source |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All endpoint details are resolved from the inventory at profile-load time, keeping the [IaC](/glossary#iac) definition portable across network changes.

### Services

The node has **no services defined, detected, or planned** at this time:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This is by design. As a diskless worker, worker-01 is a **blank slate** — it accepts workloads assigned by the cluster scheduler rather than running persistent daemons. When the `seaweedfs-volume` future role is activated, service definitions (likely a `seaweedfs-filer` or `seaweedfs-volume` systemd unit) will be added here.

### Role Progression

| Stage | Roles |
|---|---|
| **Defined** (intent) | diskless-alpine-worker |
| **Detected** (reality) | diskless-alpine-worker |
| **Future** (planned) | seaweedfs-volume |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. This means the node won't trigger drift alerts when it's still running as a plain worker, even though a SeaweedFS volume role is planned.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless node, worker-01 relies on **network boot** (PXE/DHCP/TFTP) to load its Alpine Linux image into [RAM](/glossary#ram). The typical boot chain:

1. **DHCP** assigns an IP from `${INVENTORY.worker-01.ip}`.
2. **PXE/TFTP** delivers the Alpine netboot image.
3. **Init system** (defined in `${INVENTORY.worker-01.init}`) brings up the minimal userspace.
4. **SSH** becomes available on `${INVENTORY.worker-01.ssh_port}` for remote access.

No persistent storage means no `fstab` entries, no journal persistence, and no local package cache. Any state is lost on reboot.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node status and merges it with metadata. For worker-01, the pipeline:

- Reads the node's entry from `inventory.json`.
- Applies the default metadata: `role_badge: "WORKER"`, `purpose: "Cluster node."`.
- Builds the topology JSON with the node's live telemetry data.
- Compares defined vs. detected services — since both are empty, no service drift is flagged.

### Systemd & Playbooks

No systemd units are currently defined for worker-01. When the node is provisioned for workloads, units will follow the homelab convention seen on other nodes (e.g., `qdrant.service`, `llama-server.service` on `agx-orin`). Any Ansible playbooks targeting worker-01 would need to account for the diskless nature — no persistent package installs, no config file writes to disk, and all state managed in RAM or remote mounts.

### Drift Monitoring

The node's drift status is **none**, meaning discovery confirms the node is running exactly what the operator defined. The `profile_infra.yaml` state semantics enforce this:

- **Defined** = operator-authored intent (authoritative).
- **Detected** = machine-observed reality (read-only, refreshed by discovery).
- **Future** = planned work (excluded from drift calculations).

Since `defined` and `detected` both show `active` status with matching roles, worker-01 is healthy and in sync.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads its OS image over Ethernet at startup. |
| **DHCP** | Dynamic Host Configuration Protocol — the service that automatically assigns IP addresses to devices joining a network. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol often used during PXE boot to deliver boot images. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain. |
| **SSH** | Secure Shell — a protocol for securely accessing and controlling a remote machine over a network. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning IT infrastructure using machine-readable definition files rather than manual processes. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard. SeaweedFS provides an S3-compatible layer. |
| **Drift** | The difference between what an operator *intends* a system to look like (defined) and what it *actually* looks like (detected). Zero drift means perfect alignment. |
| **RAM disk** | A portion of RAM used as if it were a disk drive. Data is lost on power-off, making it ideal for stateless/diskless operations. |
| **SeaweedFS** | An open-source distributed object storage system designed for horizontal scaling, often used as a lightweight S3-compatible alternative. |
| **Alpine Linux** | A security-oriented,

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:52 AM EST.*
