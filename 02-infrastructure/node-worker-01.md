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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly into the manifest.

| Spec | Source Template |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is similarly templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Contrast this with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which are `registered: true`.

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a SeaweedFS volume server that would add distributed, S3-compatible object storage to the cluster.

### Services

No services are defined, detected, or planned in the current manifest. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will collect any services that appear at runtime and merge them into `expected_services`, but since the node is unreachable, no telemetry is flowing.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The root filesystem is either an NFS mount, an initramfs-based tmpfs, or a RAM disk. This means:

- **No systemd units are persisted locally.** Any services brought up must be injected via the boot image or a remote configuration management pass.
- **No local state survives reboot.** Logs, caches, and temporary files are lost on power cycle.
- **Re-imaging is trivial** — update the boot image, reboot, done.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) indicates the node is either powered off, not yet network-booted, or unreachable on the management network. To resolve:

1. **Verify physical/network connectivity** — confirm the node is powered and PXE-bootable.
2. **Check DHCP/PXE infrastructure** — ensure the node's MAC address is registered in the DHCP server and the correct boot image is served.
3. **Confirm inventory.json** — validate that `worker-01`'s IP, SSH port, and FQDN are correctly populated so discovery can reach it.
4. **Re-run discovery** — once reachable, the discovery pipeline should update `detected` status and clear drift.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script builds a topology JSON from `inventory.json` and live telemetry. For `worker-01`, the default metadata assigns `role_badge: "WORKER"` and `purpose: "Cluster node."` with an empty `expected_services` list. Once the node comes online and services are defined, the telemetry pipeline will pick them up automatically.

### Planned: SeaweedFS Volume Server

When the `seaweedfs-volume` future role is activated, expect:

- A SeaweedFS volume server process running on the node.
- A new service entry in `profile_infra.yaml` under `services.defined` with a port, unit name, and state.
- The node transitioning from a bare compute resource to a storage participant in the cluster.

This would complement the existing cluster topology — `agx-orin` handles inference and RAG, `maynard-Z170N-Gaming-5` runs fast-tactician inference, and `worker-01` would provide the distributed storage layer.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain suffix. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where a language model retrieves relevant documents before generating a response, improving accuracy. |
| **Drift** | The mismatch between what is *defined* (intended configuration) and what is *detected* (actual observed state). Drift signals that a node has changed, is misconfigured, or is unreachable. |
| **Diskless** | A machine with no local storage drive; it boots and runs entirely from network-served images in RAM. |
| **SeaweedFS** | An open-source distributed object storage system that provides an S3-compatible API, designed for storing large amounts of small files efficiently. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., PXE, RAG, FQDN). |
| **Init** | The initialization system — the first process that starts on boot and manages all other services (e.g., systemd, OpenRC). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable configuration files rather than manual processes. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:11 AM EST.*
