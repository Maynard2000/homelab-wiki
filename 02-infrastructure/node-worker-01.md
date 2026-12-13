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
| Status (detected) | active |
| Drift | none |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | diskless-alpine-worker |

Defined and detected states are in full alignment — no drift.

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments.

| Property | Source |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field resolves to an Alpine Linux netboot image. The init system and Docker availability are inventory-driven, allowing the same profile to describe physical or virtual workers interchangeably.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The endpoint block follows the standard cluster schema. SSH access is the primary management path; there are no exposed service ports because no services are defined.

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this role will require a corresponding service definition (SeaweedFS volume server) and likely a persistent data mount or peer-discovery configuration.

### Services

```
services:
  defined: []
  detected: []
  future: []
```

No services are currently declared, detected, or planned at the service level. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will still collect this node's heartbeat and include it in topology JSON, but `expected_services` will remain empty until a service is added to the profile.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot (PXE/iPXE or equivalent) to load its Alpine Linux kernel and initramfs into RAM. The boot process typically involves:

1. **DHCP** — assigns an IP from the pool defined in `${INVENTORY.worker-01.ip}`.
2. **PXE/TFTP** — delivers the bootloader and kernel.
3. **Initramfs** — Alpine's minimal root filesystem loads into a tmpfs (RAM disk).
4. **SSH** — once booted, the node is reachable via the configured SSH port for remote management.

No systemd units or Ansible playbooks are currently wired to this node because it carries no persistent services. When the `seaweedfs-volume` role is activated, expect:

- A new service entry in `profile_infra.yaml` under `worker-01.services.defined` with a unit name (e.g., `seaweedfs-volume.service`), a port, and state `enabled`.
- A corresponding systemd unit file deployed via the homelab IaC repo (`~/homelab-iac`).
- Detection logic in the telemetry collector to verify the service is running and reporting.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script builds a topology JSON from `inventory.json` and live telemetry. For `worker-01`, the default metadata payload assigns:

```python
{"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []}
```

This means the node appears in cluster dashboards as a generic worker with no expected services — consistent with its current bare state.

### Drift Monitoring

The `status.drift: none` field confirms that the operator-defined intent (active, diskless-alpine-worker) matches the machine-observed reality. The discovery pipeline periodically reconciles `defined` vs. `detected` states. Any divergence — such as an unexpected service appearing or the node failing to boot — would surface as a drift flag.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol often used during PXE boot to deliver kernel images. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed object storage. |
| **RAM disk / tmpfs** | A block of RAM mounted as a filesystem, used here as the root filesystem for the diskless node. |
| **Drift** | The difference between operator-defined intent (`defined`) and machine-observed reality (`detected`). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed object storage system designed for high performance with small files. |
| **Initramfs** | Initial RAM filesystem — a temporary root filesystem loaded into memory during the boot process. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `worker-01.homelab.local`). |
| **Systemd** | The init system and service manager used on most modern Linux distributions; manages unit files for services. |
| **Topology JSON** | A structured JSON document describing the cluster's nodes, roles, and services, built by the telemetry pipeline. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:15 AM EST.*
