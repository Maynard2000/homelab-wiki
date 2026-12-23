# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine intended to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data-migration concerns.

The node currently runs **no defined services** (`services.defined: []`, `services.detected: []`). It is a bare compute resource, ready to accept workloads as the cluster's needs evolve. Its `future` role of `seaweedfs-volume` indicates a planned expansion into distributed object storage, which would give the cluster a horizontally-scalable S3-compatible layer.

### Current Status

| Field | Value |
|---|---|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | diskless-alpine-worker |

Defined and detected states are fully aligned — **no drift is present**. The node is reachable by discovery, and its runtime role matches the operator-authored intent. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's bare state.

---

## Configuration & Components

### Hardware

Hardware specs are templated through the inventory system, keeping the profile portable across physical replacements:

| Spec | Value |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

All values resolve at runtime from `~/homelab-iac/inventory.json`. This indirection means the node's profile in `profile_infra.yaml` never needs editing when hardware is swapped — only the inventory file is updated.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is registered (`registered: true`) and discoverable by the telemetry pipeline.

### Services

| Category | Services |
|---|---|
| Defined | *(none)* |
| Detected | *(none)* |
| Future | *(none)* |

No [systemd](/glossary#systemd) units, Docker containers, or network listeners are declared. The node is intentionally empty — a blank slate for workload assignment.

### Role Lifecycle

| Stage | Role |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | `diskless-alpine-worker` |
| Future | `seaweedfs-volume` |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When `seaweedfs-volume` is promoted to `defined`, the node will run a SeaweedFS volume server, contributing distributed object storage to the cluster.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` follows a PXE boot chain:

1. **[DHCP](/glossary#dhcp)** assigns an IP from the homelab subnet.
2. **PXE/TFTP** delivers the Alpine netboot kernel and [initramfs](/glossary#initramfs).
3. The kernel loads into RAM; an initramfs script mounts a root filesystem ([NFS](/glossary#nfs), iSCSI, or [tmpfs](/glossary#tmpfs) overlay).
4. No local disk is written to — all state is ephemeral.

This means there is **no systemd unit management** on the node itself today, since no services are defined. Any future service deployment (e.g., [SeaweedFS](/glossary#seaweedfs)) would require either baking the unit into the initramfs or pulling it via a configuration management pass at boot.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node data and merges it with metadata from `profile_infra.yaml`. For worker-01:

- The node appears in the topology JSON with its detected status.
- Since `services.defined` is empty, the `expected_services` list remains empty — no service drift alerts will fire.
- The default metadata (`role_badge: "WORKER"`, `purpose: "Cluster node."`) applies unless overridden by explicit inventory metadata.

### Drift Monitoring

Drift is calculated by comparing `defined` vs. `detected` states. For worker-01:

- **Roles**: defined matches detected → no drift.
- **Services**: both empty → no drift.
- **Status**: both `active` → no drift.

The node will only trigger drift alerts if a service is added to `defined` but fails to appear in `detected`, or if the role changes without an operator update.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the expected deployment path is:

1. Add a service entry to `profile_infra.yaml` under `worker-01.services.defined` with the SeaweedFS volume unit name and port.
2. Ensure the diskless boot image includes the SeaweedFS binary or pulls it at startup.
3. Configure the volume server to write data to a remote or replicated storage target (since local disk is absent).
4. Update `status.future` to reflect the new service state.

No playbooks or [Ansible](/glossary#ansible) roles are currently wired for worker-01 — the node is in a pre-service state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from the network instead of a local disk. The machine requests an IP via DHCP, then downloads a boot image via TFTP. |
| **TFTP** | Trivial File Transfer Protocol — a simple, lightweight file transfer protocol used during PXE boot to deliver kernel and initramfs files. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain. |
| **RAM** | Random Access Memory — volatile memory. A diskless node runs entirely from RAM; all data is lost on reboot. |
| **NFS** | Network File System — a protocol allowing a machine to mount a remote directory as if it were a local disk. |
| **iSCSI** | Internet Small Computer Systems Interface — a protocol that delivers block-level storage over a network, often used for diskless boot targets. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard. SeaweedFS provides an S3-compatible layer. |
| **Drift** | The difference between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Zero drift means intent and reality are aligned. |
| **Initramfs** | Initial RAM Filesystem — a temporary root filesystem loaded into memory during boot, used to prepare the real root filesystem or run early-stage setup. |
| **SeaweedFS** | An open-source distributed object storage system designed for billions of files, offering S3-compatible APIs with horizontal scalability. |
| **Systemd** | The init system and service

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:36 PM EST.*
