# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — no hardcoded IPs, RAM sizes, or OS versions in the profile itself.

| Spec | Source Template |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the registration handshake with the cluster's discovery and telemetry pipeline. Compare this to `maynard-Z170N-Gaming-5` and `orin-nano`, which are both `registered: true` and actively reporting.

### Role Roadmap

| Phase | Role | Notes |
|---|---|---|
| Defined (now) | diskless-alpine-worker | Stateless compute |
| Future (planned) | seaweedfs-volume | S3-compatible storage |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` mismatches trigger drift alerts.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose of `"Cluster node."` to any node without explicit metadata. It also merges `expected_services` from the node's `services.defined` list into the telemetry payload. Since `worker-01` has an empty services list, its telemetry entry will carry no expected services — consistent with its bare-worker role.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The root filesystem is mounted as a tmpfs overlay. Any persistent state — logs, caches, temporary build artifacts — must be directed to remote storage or explicitly discarded on reboot.

### Ports & Services

Currently **no ports are defined or detected**. The node does not expose any systemd units, Docker containers, or listening services. When the `seaweedfs-volume` role is activated, expect new port definitions (SeaweedFS typically uses ports 8333 for the volume server and 9333 for the master) to appear in `services.defined`.

### Systemd & Init

The init system is templated (`${INVENTORY.worker-01.init}`). Alpine Linux typically uses **OpenRC** rather than systemd, so service management will follow OpenRC conventions (`rc-service`, `rc-update`) unless the inventory specifies otherwise. No systemd units are currently declared for this node.

### Ansible & Playbooks

No Ansible playbooks are currently targeted at `worker-01` in the canonical files. Once the node is registered and reachable, a bringup playbook would need to:

1. Verify PXE boot and RAM disk integrity.
2. Configure network interfaces and SSH access.
3. Set `registered: true` in the inventory.
4. Run discovery to populate `roles.detected` and `services.detected`.

### Drift Resolution

To clear the current drift (`defined: active` vs. `detected: unreachable`):

1. Confirm the node is powered on and PXE-bootable.
2. Verify network connectivity (DHCP, TFTP, HTTP boot server).
3. Ensure the discovery agent can reach the node's IP on the configured SSH port.
4. Re-run discovery and confirm `detected` status updates to `active`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image via DHCP and TFTP. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard for storing files, backups, and blobs via HTTP. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain suffix. |
| **Drift** | A mismatch between what the operator *intends* (`defined`) and what the machine *actually shows* (`detected`). Drift signals misconfiguration, downtime, or unmanaged changes. |
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot — ideal for diskless nodes that need scratch space without wear. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distros. An alternative to systemd, managed via `rc-service` and `rc-update`. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system that provides an S3-compatible API. Suited for homelabs needing object storage across multiple nodes. |
| **TFTP** | Trivial File Transfer Protocol — a simple, low-overhead file transfer protocol commonly used during PXE boot to deliver kernel and initramfs images. |
| **DHCP** | Dynamic Host Configuration Protocol — the network protocol that automatically assigns IP addresses to devices joining a network. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure (servers, networks, services) through machine-readable config files rather than manual processes. |
| **RAM disk** | A block of RAM treated as a disk drive. Used in diskless boot scenarios to hold the operating system and temporary files. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:39 PM EST.*
