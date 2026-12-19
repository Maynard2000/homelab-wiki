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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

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

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a future SeaweedFS volume server that would add distributed object storage capacity to the cluster.

### Services

No services are defined, detected, or planned at this time. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When services are eventually assigned, they will follow the same pattern used on other nodes (e.g., `agx-orin` runs `qdrant`, `raphael-rag`, and `llama-server` as systemd units with declared ports).

### Registration State

The node is marked `registered: false` in the profile. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which are `registered: true` and report detected roles and services.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs. The root filesystem is mounted as a RAM disk (tmpfs or similar), meaning every reboot starts from a known-good baseline. Any persistent data must be written to remote storage — NFS, iSCSI, or a future SeaweedFS volume mount.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and merges it with live probe results. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

Because the node is currently unreachable, discovery probes return no data, and the detected state remains empty. The telemetry system will populate `services.detected` and `roles.detected` once the node comes online and its systemd units are probed.

### Drift Resolution

Drift is present because the defined state says `active` but the detected state says `unreachable`. To resolve:

1. **Verify physical/network connectivity** — confirm the node has power, network link, and PXE boot capability.
2. **Check inventory.json** — ensure `${INVENTORY.worker-01.ip}` and `${INVENTORY.worker-01.ssh_port}` are correct and reachable.
3. **Set `registered: true`** — once the node is online and discoverable, update the profile to reflect its registered status.
4. **Re-run discovery** — the telemetry pipeline should then detect the node's roles and services, clearing drift.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect a new entry in `services.defined` with a systemd unit (likely `seaweedfs-volume.service`), a declared port for S3-compatible API access, and a mount point or volume directory on remote storage. This would transform `worker-01` from a bare compute node into a storage-contributing cluster member.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing and retrieving objects. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (observed) state of a node. Drift signals that reality has diverged from the plan. |
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot — ideal for diskless, stateless nodes. |
| **SeaweedFS** | An open-source distributed object storage system designed for billions of files. It provides an S3-compatible API and horizontal scalability. |
| **IaC** | Infrastructure as Code — the practice of declaring infrastructure (servers, networks, services) in version-controlled config files rather than configuring them by hand. |
| **systemd** | The init system and service manager used by most modern Linux distributions. Services are defined as `.service` unit files and managed with `systemctl`. |
| **Telemetry** | Automated collection of data from running systems — in this homelab, the `telemetry_payload.py` script probes nodes and reports their status, roles, and loaded models. |
| **Init** | The first process that runs when a system boots (PID 1). Common init systems include systemd, OpenRC (used by Alpine), and SysVinit. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:00 AM EST.*
