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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across nodes and avoids hardcoding IPs, RAM sizes, or OS versions into the profile.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

The node's network identity is also fully templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

`worker-01` is marked `registered: false` in `profile_infra.yaml`. This means the node has not yet been formally onboarded into the cluster's discovery and management pipeline. It exists in the profile as a declared intent but has not been confirmed as reachable or enrolled by automation.

### Services

The services arrays are empty across all three states:

- **defined:** `[]` — no services are declared for this node.
- **detected:** `[]` — no services were observed at runtime (consistent with `unreachable` status).
- **future:** `[]` — no services are planned yet, though the `seaweedfs-volume` role hints at future object-storage daemons.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects node metadata and telemetry for the cluster dashboard. For `worker-01`, the default metadata assigns `role_badge: "WORKER"` and `purpose: "Cluster node."` with an empty `expected_services` list. The script merges any services declared in `profile_infra.yaml` into the expected list — since none are defined, the node will appear in topology reports as a bare worker with no running units.

---

## Deployment & Wiring

### Network Boot & Diskless Setup

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The root filesystem is either:

- A **tmpfs overlay** (fully ephemeral, wiped on reboot), or
- A **network-mounted root** (NFS/iSCSI) if persistent scratch space is needed.

No systemd units or Docker containers are currently wired to this node. Once the node becomes reachable and registered, service deployment would follow the cluster's standard bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`).

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) indicates the node is either powered off, disconnected from the network, or not yet PXE-booted. To resolve:

1. **Power on / boot** the node and confirm PXE DHCP lease acquisition.
2. **Verify reachability** — confirm SSH access on the templated port.
3. **Re-run discovery** — the telemetry collector should flip `detected` to `active` and populate `roles.detected` with `diskless-alpine-worker`.
4. **Set `registered: true`** in `profile_infra.yaml` once the node is confirmed enrolled.

### Future: SeaweedFS Volume Role

The `future` role `seaweedfs-volume` suggests this node will eventually run a SeaweedFS volume server, providing distributed, S3-compatible object storage. When activated, this would involve:

- Adding a `seaweedfs` service entry to `services.defined` with the appropriate port and systemd unit.
- Configuring the volume server to use remote or ephemeral storage backends.
- Updating the node's role badge to reflect its expanded responsibility.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **PXE/iPXE** | iPXE is an enhanced, scriptable PXE implementation that supports HTTP downloads and more flexible boot configurations. |
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot — ideal for diskless, stateless nodes. |
| **NFS** | Network File System — a protocol allowing a machine to mount a remote directory as if it were local storage. |
| **iSCSI** | Internet Small Computer Systems Interface — a protocol that presents remote storage as a block device over the network. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage systems. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system that provides an S3-compatible API. |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what is actually observed on the machine (`detected`). Drift signals configuration gaps or unreachable nodes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`). |
| **RAM** | Random Access Memory — volatile memory. Diskless nodes run entirely from RAM. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for performing a task consistently. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable config files rather than manual setup. |
| **TLA** | Three-Letter Acronym — a shorthand term made of three capital letters (e.g., RAM, SSH, PXE). |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:34 PM EST.*
