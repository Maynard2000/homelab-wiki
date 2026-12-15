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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs or hardware details into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the init system and Docker availability are critical boot-time concerns. Alpine Linux typically uses **OpenRC** as its init system, and Docker support would need to be baked into the boot image or loaded via an initramfs hook.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The node is **not registered** in the cluster's discovery registry. This explains the `unreachable` detected status — the cluster's telemetry collector (`telemetry_payload.py`) cannot reach or identify the node because it has not been added to the active node list. Registration is a prerequisite for the node to appear in topology maps, drift reports, and service-health dashboards.

### Roles

| Phase | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (observed) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. When activated, this role would designate `worker-01` as a storage volume server in a **SeaweedFS** distributed filesystem cluster — providing S3-compatible object storage with erasure coding and replication.

### Services

No services are currently defined, detected, or planned in the services block. The telemetry pipeline in `telemetry_payload.py` will automatically merge any `services.defined` entries into the `expected_services` list for topology reporting, so adding services to the YAML will propagate to dashboards without additional wiring.

## Deployment & Wiring

### Boot & Network

As a diskless node, `worker-01` requires:

- **PXE boot** (or equivalent network boot) to load the Alpine Linux kernel and initramfs into RAM.
- **DHCP + TFTP** on the local network to serve the boot image and assign an IP address.
- **SSH access** on the configured `${INVENTORY.worker-01.ssh_port}` for remote management after boot.

No systemd units or Ansible playbooks are currently associated with this node in `profile_infra.yaml`. Deployment will likely involve:

1. Adding the node's hardware fingerprint to the PXE/DHCP server configuration.
2. Registering the node in `inventory.json` so that `profile_infra.yaml` can resolve its `${INVENTORY.worker-01.*}` templates.
3. Setting `registered: true` once the node is reachable and discoverable.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) will clear once:

- The node is powered on and network-booted.
- Its IP and SSH port are reachable from the cluster's discovery mechanism.
- The telemetry collector can poll it and report runtime state.

Until then, the node is in a **defined-but-dark** state — declared in IaC but not yet observable.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect:

- A `seaweedfs-volume` systemd unit (or equivalent OpenRC service) to be added to `services.defined`.
- Port bindings for SeaweedFS volume server traffic (typically `8080` for HTTP/S3 API).
- Persistent or replicated storage targets — a design tension with the diskless architecture that will need resolution (e.g., attaching remote volumes via iSCSI, NFS, or using RAM-backed storage with replication).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol used during boot to download files (like kernel images). |
| **IaC** | Infrastructure as Code — managing servers and networks through declarative config files rather than manual setup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage. |
| **SSH** | Secure Shell — encrypted protocol for remote command-line access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`). |
| **Drift** | A mismatch between what is *declared* (intent) and what is *observed* (reality) on a node. |
| **SeaweedFS** | An open-source distributed storage system designed for billions of files, with S3-compatible API support. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd. |
| **Initramfs** | Initial RAM filesystem — a temporary root filesystem loaded into memory during boot. |
| **Telemetry** | Automated collection of metrics and state data from nodes for monitoring and reporting. |
| **RAM-backed** | Data stored in volatile memory (RAM) rather than on disk — fast but lost on power-off. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:40 AM EST.*
