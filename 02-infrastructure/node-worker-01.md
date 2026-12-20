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

Hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at deploy time from the central `inventory.json`. This is standard practice for diskless nodes whose hardware may vary across boots or physical units.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All endpoint values are inventory-templated. The node is **not registered** (`registered: false`), meaning it has not yet completed the registration handshake with the cluster's discovery or orchestration layer.

### Roles

| Phase | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. SeaweedFS is a distributed, S3-compatible object store. When this role activates, `worker-01` will host volume servers contributing disk capacity to the cluster's object-storage tier — a natural fit for a diskless node that gains ephemeral block storage at boot.

### Services

No services are defined, detected, or planned in the current profile. The `services` block is empty across all three phases. This is expected for a node that has not yet been brought online.

---

## Deployment & Wiring

### Network Boot & Registration

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM. The boot process pulls a kernel and initramfs from a provisioning server, then mounts a root filesystem in a tmpfs or RAM disk. Because `registered: false`, the node has not yet completed cluster registration — the typical flow would be:

1. **PXE boot** — node fetches Alpine image from the boot server.
2. **First-boot registration** — a cloud-init or custom script contacts the cluster's inventory service and sets `registered: true`.
3. **Discovery pickup** — the telemetry pipeline detects the node and populates `roles.detected` and `services.detected`.

### Telemetry & Drift

The `lab-runner/telemetry_payload.py` script collects live telemetry and compares it against the `profile_infra.yaml` intent. For worker-01, the script would apply the default metadata:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

Since the node is unreachable, no live telemetry is collected. The drift flag (`drift: present`) is set because `defined: active` does not match `detected: unreachable`. Per the state semantics in `profile_infra.yaml`:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

### Ports & systemd

No ports are exposed and no systemd units are defined. When `seaweedfs-volume` activates, expect a new service entry with a dedicated port (typically `8080` for SeaweedFS volume servers) and a corresponding `seaweedfs-volume.service` unit.

### Playbooks & IaC

The node is managed through `homelab-iac/profile_infra.yaml`. Any bringup would follow the **Service Bringup Standard Operating Procedure** (`homelab-iac/docs/runbooks/service-bringup-sop.md`), which governs how new services are declared, deployed, and verified across the cluster.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **IaC** | Infrastructure as Code — the practice of defining server configs, services, and network rules in version-controlled files (like YAML) rather than clicking through GUIs. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means any system that speaks the same API. |
| **Drift** | The gap between what the operator *wants* (defined state) and what the machine *actually is* (detected state). Drift means something has changed or a system is down. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a machine, e.g., `worker-01.lab.internal`. |
| **Init** | Initialization system — the first process that runs at boot and manages all other services. Common options: `systemd`, `OpenRC`, `runit`. |
| **Tmpfs** | Temporary file system — a RAM-backed filesystem. Data lives only until reboot, making it ideal for diskless nodes. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with an S3-compatible API. Used here as a planned future role for object storage. |
| **Telemetry** | Automated collection of runtime data (uptime, services, roles) from machines, used to detect drift and monitor cluster health. |
| **Registered** | Whether a node has completed its first-boot handshake with the cluster's discovery system. `false` means the cluster doesn't yet know about it. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:01 AM EST.*
