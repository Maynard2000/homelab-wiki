# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative profile.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS and init system are loaded into a RAM disk at boot. Alpine Linux is the likely choice for its small footprint (~5 MB netboot image) and musl-based minimalism.

### Endpoint & Registration

| Field | Value |
|---|---|
| Registered | `false` |
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The `registered: false` flag means the node has not yet completed its first registration handshake with the cluster's discovery or telemetry pipeline. This is consistent with the `detected: unreachable` status — the control plane cannot observe the node because it either hasn't booted or hasn't been wired into the network yet.

### Roles

| Phase | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition from a generic compute worker to a dedicated SeaweedFS volume server. SeaweedFS provides S3-compatible object storage with erasure coding and replication — a natural fit for a diskless node that would serve as a cache or ephemeral volume tier. When this role activates, the node would run `seaweed-fuse` or `weed volume` as a systemd service, exposing ports for filer and volume-server traffic.

### Services

No services are currently defined, detected, or planned in the `services` block. The `future` services list is also empty, meaning the SeaweedFS role has not yet been broken down into concrete systemd units or port mappings. This is the primary gap to close before the node can fulfill its planned role.

---

## Deployment & Wiring

### Network Boot & Diskless Setup

As a diskless node, `worker-01` relies on network boot infrastructure. The typical chain is:

1. **DHCP/PXE** — the node's NIC requests an IP and fetches a boot image via TFTP/HTTP.
2. **RAM disk load** — the Alpine netboot image (or a custom initramfs) loads entirely into RAM.
3. **Overlay or scratch** — any writable layer uses a tmpfs or RAM-backed overlay filesystem. On reboot, all state is lost.

No specific PXE server, TFTP root, or boot-image URL is declared in `profile_infra.yaml` for this node. That configuration likely lives in the network boot server's own config (e.g., dnsmasq, iPXE, or a dedicated PXE stack) outside the homelab-iac repo.

### Systemd & Service Management

Since `services.defined` is empty, there are no systemd units to manage on this node today. When the `seaweedfs-volume` role is activated, the expected pattern — based on other nodes in the cluster — would be:

- A `.service` unit file placed in `/etc/systemd/system/` (or delivered via a configuration management playbook).
- The unit enabled and started, with its port declared in `profile_infra.yaml` under `services.defined`.
- Discovery telemetry (`lab-runner/telemetry_payload.py`) would then pick up the running service and populate `services.detected`.

### Ansible Playbooks & Automation

The homelab-iac repo uses Ansible for node provisioning. For `worker-01`, the playbook would need to:

1. Configure the PXE boot entry (if not already present).
2. Set up the RAM-based root filesystem.
3. Install and configure any future services (SeaweedFS volume server).
4. Register the node with the telemetry pipeline so `registered` flips to `true`.

No playbook-specific paths or variables are declared in the current profile for this node beyond the inventory template references.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) must be resolved before the node can be considered operational. Steps:

1. Verify physical or virtual network connectivity.
2. Confirm the PXE boot server is serving the correct image.
3. Ensure the node's MAC address is registered in DHCP.
4. Once reachable, confirm discovery picks up the node and `detected` status updates to `active`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. Uses DHCP and TFTP. |
| **TFTP** | Trivial File Transfer Protocol — a simple, low-overhead file transfer protocol commonly used during network boot to deliver kernel and initramfs images. |
| **RAM disk / tmpfs** | A block device or filesystem stored entirely in volatile memory (RAM). Data is lost on reboot — ideal for diskless, stateless nodes. |
| **Drift** | A mismatch between the operator-defined desired state (`defined`) and the machine-observed actual state (`detected`). Indicates configuration divergence or unreachability. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system with S3-compatible API support. Designed for storing large amounts of files with efficient metadata management. |
| **S3** | Simple Storage Service — Amazon's object storage API, now a de facto industry standard for object storage interfaces. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a specific machine, including the hostname and domain suffix (e.g., `worker-01.homelab

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:26 AM EST.*
