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

| Spec | Source Template |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the init system is likely a minimal PID-1 (e.g., `busyinit` or Alpine's built-in `initramfs` boot) rather than a full systemd or OpenRC stack. Docker support is declared via template but no containers are currently defined.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The node is **not registered** in the cluster's authoritative registry. This means it has not completed the onboarding handshake — likely because it is currently unreachable (consistent with `status.detected: unreachable`). Registration would typically involve the node appearing in discovery scans and being acknowledged by the control plane.

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role of `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed, S3-compatible object storage to the cluster.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This is consistent with a bare worker node that accepts workloads on demand rather than running persistent daemons.

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux kernel and initramfs into RAM. The boot process typically follows this sequence:

1. **DHCP** — node requests an IP lease and receives the PXE boot filename.
2. **TFTP** — kernel and initramfs are fetched from the boot server.
3. **Initramfs** — Alpine's initramfs mounts a root filesystem (often via NFS, iSCSI, or a tmpfs overlay).
4. **Handoff** — the node reaches multi-user runlevel with no persistent disk writes.

### Telemetry & Discovery

The `lab-runner/telemetry_payload.py` script collects telemetry from cluster nodes. For `worker-01`, the default metadata assigns:

- `role_badge`: `"WORKER"`
- `purpose`: `"Cluster node."`
- `expected_services`: `[]`

Since the node is currently unreachable, telemetry collection will not return live data for this host. The topology builder (`build_topology_json`) reads from `inventory.json` and merges metadata, but live telemetry requires the node to be online and responding.

### Bringing the Node Online

To resolve the current drift (`defined: active` vs. `detected: unreachable`):

1. **Verify physical/network connectivity** — confirm the node is powered on and connected to the lab network.
2. **Check PXE/DHCP infrastructure** — ensure the boot server is serving the correct Alpine image and the node can reach it.
3. **Confirm inventory values** — validate that `${INVENTORY.worker-01.ip}`, `${INVENTORY.worker-01.ssh_port}`, and `${INVENTORY.worker-01.fqdn}` in `inventory.json` are accurate and current.
4. **Register the node** — once reachable, update `registered: true` in `profile_infra.yaml` (or via the IaC workflow) so the control plane acknowledges the node.
5. **Re-run discovery** — trigger a discovery scan to populate `roles.detected` and `services.detected`, clearing drift.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will run a SeaweedFS volume server process. This would require:

- Defining the service in `profile_infra.yaml` under `services.defined` (name, port, unit, state).
- Ensuring sufficient RAM for volume caching (diskless nodes are RAM-bound).
- Network configuration for S3-compatible API access and inter-node replication.

No systemd units or Ansible playbooks are currently defined for this node. Deployment automation will need to be authored when the role transitions from `future` to `defined`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining a network automatically. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used during network boot to deliver kernel images. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`). |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a compatibility standard for self-hosted storage. |
| **RAM** | Random Access Memory — volatile memory; on diskless nodes, all computation and storage happens here. |
| **PID 1** | The first process started by the kernel; acts as the ancestor of all other processes and handles system initialization. |
| **Initramfs** | Initial RAM filesystem —

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:56 AM EST.*
