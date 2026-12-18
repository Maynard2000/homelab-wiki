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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly in the manifest.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS image is delivered via network boot. Alpine Linux is chosen for its tiny footprint (~5 MB netboot image), musl libc, and minimal package surface — ideal for a RAM-only workload runner.

### Endpoint & Registration

| Field | Value |
|---|---|
| Registered | `false` |
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not yet registered** in the cluster's discovery system. This explains the `unreachable` detected status — the telemetry collector (`lab-runner/telemetry_payload.py`) cannot probe a node that hasn't been added to the active discovery set. Registration is a prerequisite for drift detection, service monitoring, and topology reporting.

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. SeaweedFS is a distributed object store with S3-compatible API support. When activated, this node would host volume servers contributing storage capacity to the cluster's object store layer, complementing the existing compute-only topology.

### Services

No services are defined, detected, or planned at this time. The empty service arrays mean:

- No systemd units are expected to run.
- No ports are allocated.
- The telemetry collector will report zero services for this node.

When the `seaweedfs-volume` role is activated, expect at minimum a `seaweed-filer` or `seaweed-volume` systemd unit with associated ports (typically 8080 for filer, 8081 for volume, 9333 for master).

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` requires:

1. **DHCP/PXE infrastructure** on the lab network to serve the Alpine netboot image.
2. **TFTP/HTTP boot server** delivering the kernel and initramfs.
3. **Post-boot configuration** — either embedded in the initramfs or fetched via a cloud-init-style mechanism from the IaC repo.

The node's `init` field (templated from inventory) will specify the init system — likely OpenRC, Alpine's default.

### Telemetry & Discovery Integration

The `lab-runner/telemetry_payload.py` script builds topology JSON by reading `inventory.json` and collecting live telemetry. For `worker-01`, the telemetry pipeline currently:

- Reads the node's metadata (role badge: `WORKER`, purpose: `Cluster node.`)
- Finds no expected services to probe
- Reports the node as unreachable because `registered: false`

To bring the node online, set `registered: true` in `profile_infra.yaml` and ensure the IP/FQDN are resolvable from the telemetry runner's network.

### Drift Resolution

Current drift (`defined: active` vs. `detected: unreachable`) will resolve once:

1. The node is physically powered on and network-booted.
2. Registration is flipped to `true`.
3. The discovery probe can reach the node's SSH port.

No Ansible playbooks or systemd units are currently associated with this node — it is a blank slate awaiting workload assignment.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. The machine fetches a boot image via DHCP + TFTP. |
| **S3** | Amazon Simple Storage Service — AWS's object storage API, now an industry-standard interface for distributed object stores like SeaweedFS. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative config files (here, `profile_infra.yaml` and `inventory.json`) rather than manual setup. |
| **Drift** | The divergence between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Drift signals misconfiguration or downtime. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `worker-01.lab.local`). |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage, HDFS-like file systems, and disk optimization via small-file consolidation. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Popular for containers and diskless/netboot scenarios due to its ~5 MB base image. |
| **Init (system)** | The first process started at boot (PID 1). Alpine uses OpenRC by default; other nodes may use systemd. |
| **Telemetry** | Automated collection of runtime metrics and state from cluster nodes, used here to detect drift and build topology maps. |
| **Netboot** | Booting a machine entirely over the network — no local OS installation required. The entire runtime lives in RAM. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:03 AM EST.*
