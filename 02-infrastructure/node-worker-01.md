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

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

| Field | Source |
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

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a SeaweedFS volume server that would add distributed, S3-compatible object storage to the cluster.

### Services

Both `services.defined` and `services.detected` are empty arrays. No systemd units, Docker containers, or network listeners are declared or observed. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will collect any services that appear at runtime and merge them into the expected-services list, but currently nothing is reported.

---

## Deployment & Wiring

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been onboarded into the active Ansible inventory or discovery loop. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and reachable.

### Bringing the Node Online

To activate `worker-01`, the following steps align with the cluster's standard operating procedures:

1. **Inventory entry** — Add the node's real IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker version to `~/homelab-iac/inventory.json` under the `worker-01` key.
2. **PXE / boot media** — Provision a diskless Alpine Linux image via PXE boot (or equivalent netboot mechanism). The kernel and initramfs load into RAM; no local disk is required.
3. **Network reachability** — Ensure the node can reach the cluster's SSH endpoints and that firewall rules permit the templated `ssh_port`.
4. **Set `registered: true`** — Flip the flag in `profile_infra.yaml` once the node is reachable and verified.
5. **Discovery refresh** — Run the telemetry/discovery pipeline to populate `roles.detected` and `services.detected`, clearing drift.

### Ports & systemd

No ports or systemd units are currently declared. When the `seaweedfs-volume` future role is activated, a SeaweedFS volume server unit will be added to `services.defined` with its port, unit name, and desired state (`enabled`). The telemetry collector will then verify it appears in `services.detected` at runtime.

### Drift Resolution

Drift is present because `status.defined: active` but `status.detected: unreachable`. Once the node boots and becomes reachable, the next discovery cycle should update `detected` to `active`, resolving drift. If the node remains unreachable after boot, check:

- PXE boot success (DHCP + TFTP logs on the boot server)
- Network cabling and switch port configuration
- SSH daemon availability on the Alpine image
- Firewall rules blocking the templated SSH port

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. The machine fetches a boot image via DHCP and TFTP. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host on the network. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry-standard interface for storing and retrieving data objects via HTTP. |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what is actually observed on the machine (`detected`). Drift signals configuration divergence. |
| **Diskless** | A system that boots and runs entirely from network-fetched images in RAM, with no persistent local storage. Rebooting restores a clean state. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with an S3-compatible API, designed for storing large amounts of files at low cost. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool used for configuration management and application deployment; the homelab uses it to provision and manage cluster nodes. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol commonly used during PXE boot to deliver boot images to clients. |
| **DHCP** | Dynamic Host Configuration Protocol — the network protocol that assigns IP addresses to devices automatically when they join a network. |
| **RAM disk** | A portion of RAM treated as a block device, used here as the root filesystem for the diskless node. |
| **Telemetry** | Automated collection of runtime data (services, status, models loaded) from cluster nodes, used to populate the `detected` state in the inventory. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:33 PM EST.*
