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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model / Hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been fully onboarded into the cluster's discovery and telemetry pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which carry `registered: true` and have detected roles/services.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This is consistent with a diskless worker whose role is to accept externally-scheduled workloads rather than host persistent daemons.

### Role Roadmap

| Phase | Role | Notes |
|---|---|---|
| Defined (now) | `diskless-alpine-worker` | Stateless compute |
| Future (planned) | `seaweedfs-volume` | Distributed object storage |

The `seaweedfs-volume` role would transform this node into a storage participant, likely running SeaweedFS volume servers to provide S3-compatible object storage across the cluster. This is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs. The root filesystem is mounted as a RAM disk (tmpfs), and any persistent state must be handled externally — via NFS, iSCSI, or distributed storage once `seaweedfs-volume` is activated.

### Telemetry & Discovery

The node is currently **unreachable** by the telemetry pipeline. The `lab-runner/telemetry_payload.py` script collects live telemetry from registered nodes and merges it with metadata from `_merged_meta()`. Because `worker-01` is `registered: false`, it will not appear in live telemetry collections until onboarding is complete.

To bring the node online:

1. **Set `registered: true`** in `profile_infra.yaml` once the node is reachable.
2. **Ensure inventory.json** contains valid entries for all `${INVENTORY.worker-01.*}` templates.
3. **Verify SSH connectivity** on the configured `ssh_port` so discovery can probe the node.
4. **Run discovery** to populate `roles.detected` and `services.detected`.

### Drift Resolution

Drift is currently `present` because `status.defined` is `active` but `status.detected` is `unreachable`. Once the node is powered on, network-booted, and reachable, discovery should flip `detected` to `active` and clear the drift flag.

### Future: SeaweedFS Integration

When the `seaweedfs-volume` role is activated, expect:

- A `seaweedfs` service entry in `services.defined` with a volume server port and systemd unit.
- Persistent storage mounts or RAM-backed volume directories.
- Integration with the cluster's S3-compatible API layer.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **SOP** | Standard Operating Procedure — a documented step-by-step process for completing a task consistently. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution over a network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lan`). |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a de facto standard for compatible storage systems. |
| **tmpfs** | Temporary File System — a RAM-backed filesystem; data is lost on reboot. |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what discovery actually observes (`detected`). |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage with horizontal scalability. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using the first letters of each word in a term. |
| **RAM** | Random Access Memory — volatile, high-speed memory used for running workloads; cleared on power-off. |
| **Init** | Initialization system — the first process started at boot (e.g., systemd, OpenRC) that manages all other services. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:46 PM EST.*
