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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs or hostnames.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. When activated, this node would host SeaweedFS volume servers, contributing distributed, S3-compatible object storage to the cluster. This would complement existing services on other nodes (e.g., Qdrant vector search on `agx-orin`, llama-server inference on `maynard-Z170N-Gaming-5`).

### Services

No services are currently defined, detected, or planned in the `services` block. The node is intentionally blank — a clean slate awaiting workload assignment.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the active cluster management pipeline. Registration would typically involve:

1. Adding the node's SSH key to the homelab-iac control node.
2. Ensuring the node appears in `inventory.json` with resolved values for all `${INVENTORY.worker-01.*}` templates.
3. Running the Ansible playbook suite (or equivalent) to apply baseline configuration.

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE). The boot process typically involves:

- **PXE/TFTP** — delivers the bootloader and kernel.
- **DHCP** — assigns an IP address from the homelab subnet.
- **Initramfs** — loads a minimal RAM-based root filesystem.
- **Overlay or NFS root** — mounts a remote root or uses a tmpfs overlay for ephemeral writes.

Because the node runs entirely in RAM, any state (logs, caches, temporary files) is lost on reboot. This is by design — it enforces immutability.

### Drift Resolution

The current drift (`defined: active`, `detected: unreachable`) indicates the node is either powered off, disconnected from the network, or not yet configured for discovery. To resolve drift:

1. **Power on / connect** the node to the homelab network.
2. **Verify PXE boot** succeeds and the node obtains an IP.
3. **Confirm SSH reachability** on the configured `${INVENTORY.worker-01.ssh_port}`.
4. **Run discovery** to update the `detected` state in `profile_infra.yaml`.

Once the node is reachable and its role badge is applied, the telemetry pipeline (`lab-runner/telemetry_payload.py`) will pick it up. The telemetry collector uses a default role badge of `WORKER` and purpose of `"Cluster node."` for nodes without explicit metadata, so `worker-01` will appear in topology reports even before full registration.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` future role is activated, the node will need:

- A SeaweedFS volume server binary or container.
- Configuration pointing to the SeaweedFS master servers.
- A systemd unit (e.g., `seaweedfs-volume.service`) added to the `services.defined` block in `profile_infra.yaml`.
- A port opened for volume server traffic (default: 8080).

This would transform `worker-01` from a blank compute node into a storage-contributing cluster member, adding horizontally-scalable object storage without dedicated hardware.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface rather than a local disk. Used here to diskless-boot Alpine Linux. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. Essential for PXE boot. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used during PXE boot to deliver bootloaders and kernels. |
| **Initramfs** | Initial RAM Filesystem — a temporary root filesystem loaded into memory during boot, used before the real root is mounted. |
| **NFS** | Network File System — a protocol allowing a machine to mount directories over the network as if they were local. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard. SeaweedFS provides S3-compatible storage. |
| **Drift** | A mismatch between the operator-defined desired state (`defined`) and the machine-observed actual state (`detected`). Indicates configuration divergence or unreachable nodes. |
| **Role Badge** | A label assigned to a node describing its intended function (e.g., `diskless-alpine-worker`). Used by telemetry and topology tools. |
| **SeaweedFS** | An open-source distributed storage system designed for large-scale small files, providing S3-compatible object storage with horizontal scalability. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable configuration files rather than manual processes. |
| **RAM** | Random Access Memory — volatile memory. A diskless node runs entirely from RAM, meaning all state is lost on power cycle. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`). |
| **Ansible** | An open-source automation tool used for configuration management, application deployment

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:13 PM EST.*
