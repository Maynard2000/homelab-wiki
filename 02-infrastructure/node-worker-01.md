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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — the YAML declares *what* a node is, while `inventory.json` declares *where* it lives.

| Spec Field | Template Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the `os` field will resolve to an Alpine Linux variant, and `init` will typically be `openrc` (Alpine's default) rather than `systemd`.

### Endpoint

| Field | Template Variable |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`), meaning it has not yet been onboarded into the cluster's discovery and telemetry pipeline.

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (observed) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, providing distributed, S3-compatible object storage across the cluster.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically merge any services added to `profile_infra.yaml` into the `expected_services` list for topology reporting, so adding a service is a single YAML edit followed by a profile re-render.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM. The boot process typically involves:

1. **PXE request** — node broadcasts DHCP, receives boot image URL.
2. **Kernel + initramfs download** — minimal Alpine netboot image fetched via TFTP/HTTP.
3. **Root filesystem in RAM** — `tmpfs` or `ramdisk` overlay; no persistent writes.
4. **Configuration injection** — post-boot scripts pull node-specific config (SSH keys, hostname, network settings) from a central source.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) indicates the node is either powered off, not yet network-booted, or unreachable on the management network. To resolve:

1. **Power on / PXE boot** the node and confirm it receives an IP from DHCP.
2. **Verify SSH reachability** on the port defined in `${INVENTORY.worker-01.ssh_port}`.
3. **Run discovery** — the telemetry collector should pick up the node and update `detected` status.
4. **Confirm drift clears** — once `detected` matches `defined`, drift should resolve to `none`.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script builds a topology JSON from `inventory.json` and live telemetry. Once `worker-01` is reachable, it will appear in the topology with its `role_badge` (defaulting to `WORKER`), purpose string, and expected services. The node's entry will be included in `build_topology_json()` output, enabling dashboard visibility.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container.
- Network connectivity to the SeaweedFS master server(s).
- Sufficient RAM to serve as a volume store (data is ephemeral unless replicated).
- A systemd (or OpenRC) service unit for lifecycle management.

This would transform `worker-01` from a bare compute resource into a storage node, adding a horizontally-scalable object storage tier to the homelab.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node sends a DHCP request, downloads a boot image, and starts up without any installed OS. |
| **PXE/iPXE** | iPXE is an enhanced, scriptable PXE implementation that supports HTTP downloads, iSCSI roots, and more flexible boot configurations than legacy TFTP-only PXE. |
| **TFTP** | Trivial File Transfer Protocol — a simple, low-overhead file transfer protocol commonly used during PXE boot to deliver initial boot files. |
| **DHCP** | Dynamic Host Configuration Protocol — the network protocol that assigns IP addresses to devices joining a network. PXE boot begins with a DHCP request. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), as opposed to a short hostname. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote terminal access to a machine. |
| **Drift** | In this homelab's state model, drift means the operator-defined intent (`defined`) does not match what discovery actually observes (`detected`). Drift signals misconfiguration, downtime, or unmanaged changes. |
| **Defined / Detected / Future** | The three-state model used in `profile_infra.yaml`: **defined** = operator-authored intent (authoritative); **detected** = machine-observed reality (read-only, refreshed by discovery); **future** = planned work, excluded from drift calculations. |
| **Diskless** | A node with no local storage for the OS. It boots entirely from the network and runs in RAM. Rebooting erases all state. |
| **tmpfs / ramdisk** | A temporary filesystem stored in

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:58 PM EST.*
