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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

| Property | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS image is delivered over the network at boot. Alpine Linux is the chosen base — its ~5 MB minimal ISO footprint and musl libc make it ideal for RAM-only operation. The `init` and `docker` fields are templated, suggesting the node may or may not run containerised workloads depending on inventory configuration.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The node is **not registered** (`registered: false`) in the cluster inventory. This means it has not been formally onboarded into the discovery and telemetry pipeline. Registration is the prerequisite for the node appearing in topology maps, health dashboards, and automated drift detection. Until registered, the cluster's telemetry collector (`lab-runner/telemetry_payload.py`) will not include it in live topology builds — it will only appear if explicitly enumerated in `inventory.json`.

### Role Definitions

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The single defined role, `diskless-alpine-worker`, describes the node's current intent: a stateless compute resource. The `future` role `seaweedfs-volume` signals a planned transition to a **SeaweedFS volume server**, which would add distributed, S3-compatible object storage to the cluster. Per the `state_semantics` in `profile_infra.yaml`, future roles are **excluded from drift calculations** — they represent planned work, not current obligations.

### Services

No services are defined, detected, or planned at this time:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This contrasts sharply with other cluster nodes like `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server`). The empty service list confirms `worker-01` is a raw compute slot — any workload assignment will require explicit service definitions added to `profile_infra.yaml`.

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless node, `worker-01` relies on network boot infrastructure (PXE/DHCP/TFTP or similar) to deliver its Alpine Linux image. The boot process typically follows this sequence:

1. **PXE boot** — node requests an IP via DHCP, fetches a bootloader via TFTP.
2. **Initramfs load** — a minimal RAM disk loads, containing network drivers and boot scripts.
3. **Root filesystem** — Alpine is loaded into a tmpfs (RAM-backed root). No persistent writes occur unless explicitly configured.
4. **Service startup** — any defined services (currently none) would be started via the node's init system.

### Telemetry & Discovery

The node's current `unreachable` detected status means the telemetry pipeline cannot confirm its runtime state. The `telemetry_payload.py` script in `lab-runner/` collects telemetry from registered nodes and merges it with metadata from `profile_infra.yaml`. Since `worker-01` is unregistered, it will not appear in live topology output unless manually added to the inventory's node list.

To resolve drift and bring the node under management:

1. **Register the node** — set `registered: true` in `profile_infra.yaml` and ensure the IP/FQDN in `inventory.json` are reachable.
2. **Verify network boot** — confirm PXE infrastructure is serving the correct Alpine image.
3. **Confirm SSH access** — validate that `${INVENTORY.worker-01.ssh_port}` is open and the node responds to discovery probes.
4. **Re-run telemetry** — execute `build_topology_json(live=True)` to confirm the node appears with correct detected state.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container delivered post-boot.
- Network connectivity to other cluster nodes for replication.
- Service definitions added to `profile_infra.yaml` under `services.defined` with appropriate port, unit name, and state.
- Persistent or replicated storage strategy (since the node is diskless, data would need to be replicated or written to remote volumes).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from network rather than local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used during PXE boot to deliver bootloaders. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining a network. |
| **RAM disk / tmpfs** | A temporary filesystem stored in volatile memory (RAM). Data is lost on reboot. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage with horizontal scalability. |
| **Drift** | The divergence between *defined* state (what the operator intends) and *detected* state (what the machine actually shows). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.homelab.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:17 AM EST.*
