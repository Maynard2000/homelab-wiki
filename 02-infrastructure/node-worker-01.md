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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS image is delivered via network boot. Alpine Linux is the chosen base — its ~5 MB minimal ISO footprint and musl-based userspace make it ideal for RAM-resident operation. The `init` and `docker` fields are templated, indicating the operator may toggle between OpenRC and Docker-initscript depending on workload requirements.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The node is **not registered** in the cluster's active registry. This aligns with its `unreachable` detected status — discovery tooling cannot confirm its presence because the node is either powered off, not yet provisioned, or operating on an isolated network segment.

### Role Roadmap

| Phase | Role | Notes |
|---|---|---|
| Defined (now) | `diskless-alpine-worker` | Bare compute |
| Future | `seaweedfs-volume` | S3-compatible storage |

The planned `seaweedfs-volume` role would transform this node from a passive worker into an active storage participant. SeaweedFS volumes are lightweight and well-suited to diskless operation — data is served from RAM-backed mounts or NFS/CIFS shares, avoiding the need for local block devices.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on PXE boot (or iPXE) to load its Alpine kernel and initramfs over the network. The provisioning chain typically follows:

1. **DHCP** assigns an IP from `${INVENTORY.worker-01.ip}`.
2. **PXE/TFTP** delivers the Alpine netboot image.
3. **Initramfs** mounts a tmpfs root and pulls any additional packages or configuration via HTTP/NFS.

No systemd units or Ansible playbooks are currently defined for this node — `services.defined` is empty. Once the node is brought online and registered, service definitions (e.g., a SeaweedFS volume server unit) would be added to `profile_infra.yaml` and deployed via the homelab's Ansible automation.

### Drift Remediation

The current drift (`defined: active` vs. `detected: unreachable`) must be resolved before the node can participate in cluster workloads. Remediation steps:

1. **Power-cycle or PXE-boot** the node to bring it online.
2. **Verify network reachability** — confirm SSH on `${INVENTORY.worker-01.ssh_port}`.
3. **Run discovery** to update `detected` state in `profile_infra.yaml`.
4. **Confirm role assignment** — `diskless-alpine-worker` should appear in `roles.detected`.

Until drift is cleared, telemetry collection (via `lab-runner/telemetry_payload.py`) will report the node as unreachable, and topology JSON will flag it accordingly.

### Telemetry Integration

The telemetry pipeline reads `inventory.json` and merges node metadata. For `worker-01`, the default payload assigns `role_badge: "WORKER"` and `purpose: "Cluster node."` with an empty `expected_services` list. Once services are defined in `profile_infra.yaml`, the telemetry script will automatically pick them up and include them in health checks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **PXE/TFTP** | The combination of PXE booting and TFTP (Trivial File Transfer Protocol), the lightweight file-delivery protocol used to send the boot image. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard for distributed storage interfaces. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **CIFS** | Common Internet File System — Microsoft's network file-sharing protocol (also known as SMB). |
| **RAM** | Random-Access Memory — volatile, fast memory; data is lost on power-off. |
| **tmpfs** | A temporary filesystem that lives in RAM, commonly used as the root filesystem for diskless boots. |
| **Drift** | A mismatch between the operator's *defined* intent and the *detected* reality of a node — signals configuration divergence or downtime. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system with an S3-compatible API, designed for billions of small files. |
| **Ansible** | An automation tool that provisions and configures machines using declarative YAML playbooks. |
| **Initramfs** | Initial RAM filesystem — a small filesystem loaded into memory during boot to prepare the real root filesystem. |
| **OpenRC** | A dependency-based init system used by Alpine Linux, an alternative to systemd. |
| **musl** | A lightweight C standard library used by Alpine Linux, favoring small size over full GNU compatibility. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.homelab.local`) identifying a specific host. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., PXE, NFS). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:07 PM EST.*
