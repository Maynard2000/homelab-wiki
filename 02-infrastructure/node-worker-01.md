# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data migration concerns.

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

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field likely references a minimal Alpine Linux image loaded via PXE/iPXE. The init system is expected to be OpenRC (Alpine's default), and Docker support is templated but not yet confirmed at runtime.

### Endpoint

| Field | Template |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`), meaning it has not yet completed the cluster onboarding handshake. Registration is the prerequisite for discovery, telemetry collection, and drift detection to function.

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Services

No services are defined, detected, or planned in the current manifest. This is intentional — `worker-01` is a blank-slate compute resource. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically merge any services added to `services.defined` into the expected-services list during topology builds, so adding a service to the YAML is sufficient to begin monitoring it.

## Deployment & Wiring

### Network Boot & Registration

As a diskless node, `worker-01` requires:

1. **PXE boot infrastructure** — a DHCP server handing out addresses and pointing to a boot server (TFTP/HTTP) serving the Alpine Linux netboot image.
2. **Initramfs or init script** — must fetch the root filesystem over the network (NFS, iSCSI, or RAM disk) and mount it read-only or as a tmpfs overlay.
3. **Cluster registration** — once booted, the node must be registered in `inventory.json` and marked `registered: true` in `profile_infra.yaml` to enter the discovery loop.

### Ports & Firewall

No service ports are currently defined. When `seaweedfs-volume` is activated, expect standard SeaweedFS ports (volume server typically uses `8080` for HTTP and `8081` for gRPC, though these may be templated via `${INVENTORY.worker-01.services.*}`).

### Systemd / OpenRC

Since the node runs Alpine Linux, service management uses **OpenRC** rather than systemd. Any future services would be managed via `/etc/init.d/` scripts or runit, not systemd units. The `unit` field in `profile_infra.yaml` would reference the OpenRC service name.

### Playbooks & Automation

The node is not yet wired into Ansible playbooks or the service bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`). To bring it online:

1. Populate `inventory.json` with real hardware values.
2. Set `registered: true` in `profile_infra.yaml`.
3. Run the discovery/telemetry pipeline to confirm reachability and clear drift.
4. Define services as needed and re-run topology generation.

### Drift Resolution

Current drift (`defined: active` vs. `detected: unreachable`) will clear once the node is powered on, network-booted, and reachable via SSH on its templated port. The telemetry collector (`lab-runner/telemetry_payload.py`) polls all registered nodes; unregistered nodes are skipped, which explains the empty detected state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a computer to boot from the network instead of a local disk. |
| **iPXE** | An open-source network boot firmware, an enhanced replacement for PXE, supporting HTTP and iSCSI boot. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol often used during PXE boot to deliver kernel images. |
| **NFS** | Network File System — a protocol allowing a machine to mount a remote directory as if it were local storage. |
| **iSCSI** | Internet Small Computer Systems Interface — a protocol that blocks-level storage over IP networks. |
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other Gentoo-derived distributions (alternative to systemd). |
| **Drift** | A mismatch between the operator-defined desired state and the machine-observed actual state. |
| **SeaweedFS** | An open-source distributed object store providing S3-compatible APIs with horizontal scalability. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now a de facto standard for S3-compatible systems. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to an exact host (e.g., `worker-01.lab.local`). |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation like PXE or NFS. |
| **RAM disk** | A block of RAM treated as a disk drive, used for temporary or boot-time storage. |
| **Ansible** | An automation tool for configuring and managing systems via YAML-based playbooks. |
| **gRPC** | A high-performance RPC framework used for service-to-service communication, often on port 8081 in SeaweedFS. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:41 PM EST.*
