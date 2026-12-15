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
| Model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the init system is likely a minimal PID-1 (such as `busybox init` or a custom Alpine boot script) rather than a full systemd tree. Docker support is declared via template but no containers are currently defined.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The `registered: false` flag means the node has not yet completed enrollment in the cluster's discovery and telemetry pipeline. Until registration is complete, the telemetry collector (`lab-runner/telemetry_payload.py`) will not receive heartbeats from this node, which explains the `detected: unreachable` status.

### Roles

| Phase | Role |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would run a SeaweedFS volume server, contributing distributed object storage capacity to the cluster.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This is consistent with the node's role as a bare worker — it provides raw compute, not application-level services.

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux kernel and initramfs into RAM. The boot process typically follows this sequence:

1. **PXE DHCP** — node requests an IP and boot filename.
2. **TFTP** — kernel and initramfs are fetched over the network.
3. **Initramfs** — Alpine boots into RAM, mounts a tmpfs root.
4. **Post-boot** — the node would need an overlay mechanism (NFS root, or a script that pulls configuration) to join the cluster.

### Registration Steps

To move `worker-01` from `registered: false` to `registered: true`, the following actions are needed:

1. **Populate `inventory.json`** — add entries for `worker-01.ip`, `worker-01.ssh_port`, `worker-01.fqdn`, `worker-01.hardware`, `worker-01.ram_gb`, `worker-01.os`, `worker-01.init`, and `worker-01.docker`.
2. **SSH key distribution** — ensure the homelab's automation user has SSH access to the node's IP on the declared port.
3. **Discovery probe** — once reachable, the telemetry collector should detect the node and update `detected` status from `unreachable` to `active`, clearing drift.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script builds a topology JSON from `inventory.json` and merges metadata from the node's role badge. For `worker-01`, the default metadata assigns:

- `role_badge`: `"WORKER"`
- `purpose`: `"Cluster node."`
- `expected_services`: `[]`

Since no services are defined, the expected-services list remains empty. Once services are added to `profile_infra.yaml` under `worker-01.services.defined`, the telemetry script will automatically pick them up and include them in the topology payload.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container.
- A systemd unit (or init script, depending on the node's init system) to manage the process.
- Network connectivity to the SeaweedFS master servers for volume registration and heartbeats.
- Sufficient RAM to buffer volume operations (critical for a diskless node).

This role addition would be declared in `profile_infra.yaml` under `worker-01.roles.future` (moving it to `defined`) and a corresponding service entry would be added under `worker-01.services.defined` with the appropriate port, unit name, and state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine contacts a PXE server via DHCP and TFTP to download a boot image. |
| **TFTP** | Trivial File Transfer Protocol — a simple, connectionless file-transfer protocol used during PXE boot to pull kernel and initramfs files. |
| **DHCP** | Dynamic Host Configuration Protocol — the network protocol that assigns IP addresses to devices joining a network. In PXE setups, it also tells the client where to find its boot files. |
| **Initramfs** | Initial RAM Filesystem — a temporary root filesystem loaded into memory during boot. For diskless nodes, this *is* the entire OS until a persistent root is mounted. |
| **tmpfs** | Temporary Filesystem — a RAM-backed filesystem. Data stored here is lost on reboot, which is exactly what makes a diskless node stateless. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), as opposed to a bare hostname. |
| **Drift** | The mismatch between *defined* state (what the operator intends) and *det

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:01 PM EST.*
