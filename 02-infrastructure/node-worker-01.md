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

All hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`):

| Spec | Value (template ref) |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware specs are expected to be minimal — Alpine Linux images typically target lightweight x86_64 or ARM boards. The `init` and `docker` fields are parameterised so that the same profile can describe a bare OpenRC-based Alpine install or a Docker-capable variant.

### Endpoint

| Field | Template Reference |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All endpoint values resolve at deploy time from `inventory.json`. The node is **not registered** (`registered: false`), meaning it has not yet been onboarded into the active discovery or SSH-accessible fleet.

### Role Definitions

| Phase | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (observed) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The gap between defined and detected roles confirms the node has never successfully reported in. The `seaweedfs-volume` future role would transform this node into a distributed storage volume server, complementing the cluster's object-storage needs.

### Services

No services are defined, detected, or planned in the current profile. The `services` block is empty across all three phases (`defined`, `detected`, `future`). This is expected for a diskless worker — workloads are typically injected at boot time via PXE configuration or a configuration-management run rather than persistent systemd units.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on **PXE boot** (Preboot Execution Environment) to load its Alpine Linux image into RAM. The provisioning chain works as follows:

1. **DHCP** assigns an IP from the pool and points the node at a TFTP/HTTP boot server.
2. **PXE bootloader** (e.g., iPXE or syslinux) fetches the Alpine netboot kernel and initramfs.
3. **Alpine setup** runs entirely in RAM (tmpfs), optionally mounting remote storage via NFS, iSCSI, or a future SeaweedFS FUSE mount.

### Ports & Connectivity

Since no services are defined, there are no persistent port bindings. The only expected network surface is:

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP/SSH | Remote access (once registered) |
| 69/UDP | TFTP | PXE boot file transfer |
| 80/HTTP | HTTP | Boot image download |

### Systemd / Init

The `init` field is templated (`${INVENTORY.worker-01.init}`). Alpine Linux uses **OpenRC** by default rather than systemd. Any service bringup would follow the cluster's Service Bringup Standard Operating Procedure (`homelab-iac/docs/runbooks/service-bringup-sop.md`), which governs how new services are declared in `profile_infra.yaml`, wired to init units, and validated through discovery.

### Playbooks & IaC Integration

The node is declared in `profile_infra.yaml` under the `worker-01` key. To bring it online:

1. **Register the node** — set `registered: true` and populate endpoint values in `inventory.json`.
2. **Resolve templates** — ensure all `${INVENTORY.worker-01.*}` variables are defined.
3. **Run discovery** — the telemetry pipeline (`lab-runner/telemetry_payload.py`) will pick up the node on its next reachability check and populate `detected` fields.
4. **Clear drift** — once the node reports in with matching roles and services, `drift` should transition from `present` to `none`.

### Drift Remediation

Current drift (`defined: active` vs. `detected: unreachable`) indicates the node is either powered off, misconfigured on the network, or not yet PXE-booted. Remediation steps:

- Verify DHCP lease and PXE chain are operational.
- Confirm the node's MAC address is in the DHCP/PXE allowlist.
- Check physical connectivity (link lights, switch port).
- Once reachable, confirm the Alpine image boots and the node appears in discovery telemetry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at power-on. |
| **DHCP** | Dynamic Host Configuration Protocol — the service that automatically assigns IP addresses to devices joining a network. |
| **TFTP** | Trivial File Transfer Protocol — a simple, lightweight file-transfer protocol commonly used during PXE boot to deliver small boot files. |
| **IaC** | Infrastructure as Code — the practice of declaring server configurations in version-controlled files (like YAML) rather than configuring machines by hand. |
| **Drift** | The mismatch between what you *intend* a system to look like (defined state) and what it *actually* looks like (detected state). Drift signals a problem. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed object store that provides an S3-compatible API. The `seaweedfs-volume` future role would turn this node into a storage server. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (and others) as an alternative to systemd. Manages which services start at boot. |
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot — ideal for diskless, state

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:21 PM EST.*
