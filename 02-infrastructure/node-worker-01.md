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

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field likely references a minimal Alpine Linux image loaded into a RAM disk (tmpfs) at boot. The init system and Docker availability are declared but not yet confirmed by discovery — both `roles.detected` and `services.detected` are empty, consistent with the node being unreachable.

### Endpoint & Registration

The node is **not yet registered** (`registered: false`). Its endpoint details — IP address, SSH port, and FQDN — are all templated from inventory and have not been resolved to concrete values in the current profile snapshot. This means the node exists in the declarative intent but has not been brought online or discovered by the telemetry pipeline.

| Endpoint Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Roadmap

| Phase | Role | Notes |
|---|---|---|
| Defined (now) | diskless-alpine-worker | Stateless compute |
| Future (planned) | seaweedfs-volume | S3-compatible storage |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` mismatches trigger drift alerts.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` requires network-based provisioning. The typical flow:

1. **PXE boot** — the node's NIC requests an address and boot image via DHCP/TFTP.
2. **RAM disk load** — Alpine Linux (or a custom initramfs) loads entirely into memory.
3. **Configuration injection** — cloud-init or a custom script pulls node-specific config (hostname, SSH keys, inventory metadata) from a central source.
4. **Service registration** — once online, the node reports to the telemetry pipeline (`lab-runner/telemetry_payload.py`), which collects runtime state and compares it against `profile_infra.yaml`.

### Telemetry Integration

The telemetry collector (`telemetry_payload.py`) reads `inventory.json` and merges node metadata. For `worker-01`, the default payload assigns:

- `role_badge`: `"WORKER"`
- `purpose`: `"Cluster node."`
- `expected_services`: `[]` (empty — no services defined)

Since the node is currently unreachable, no telemetry is being collected. The topology JSON builder (`build_topology_json`) will include the node in its output once `inventory.json` is populated with a live entry.

### Drift Resolution

To clear the current drift state:

1. **Bring the node online** — ensure PXE/DHCP infrastructure is serving the boot image and the node can reach the network.
2. **Resolve inventory templates** — populate `inventory.json` with concrete values for IP, SSH port, FQDN, hardware model, RAM, OS, init, and Docker fields.
3. **Set `registered: true`** — once the node is reachable and verified, flip the registration flag in `profile_infra.yaml`.
4. **Confirm discovery** — run the telemetry pipeline and verify that `roles.detected` and `services.detected` populate correctly.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container.
- Network-accessible storage targets (the diskless constraint means data lives on remote mounts or is replicated).
- A systemd unit or equivalent service definition added to `services.defined` in `profile_infra.yaml`.
- Port assignments for the volume server (typically 8080 for S3 API, 9333 for master).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as an industry standard for storing files via HTTP. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`). |
| **Drift** | A mismatch between what the operator *intends* (`defined`) and what the machine *actually reports* (`detected`). |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol used during PXE boot to download boot images. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining a network automatically. |
| **tmpfs** | A temporary filesystem that lives in RAM; data is lost on reboot — ideal for diskless nodes. |
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup. |
| **SeaweedFS** | An open-source distributed file system designed for small files at scale, with an S3-compatible API. |
| **Init system** | The first process started at boot (PID 1) that manages all other services — e.g., systemd, OpenRC. |
| **Telemetry** | Automated collection of runtime data (status, services, models) from nodes for monitoring and drift detection. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:00 PM EST.*
