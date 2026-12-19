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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model / Hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. When activated, this node would host SeaweedFS volume servers, contributing distributed, S3-compatible object storage to the cluster. This would complement existing services (e.g., Qdrant on `agx-orin`) by providing a scalable blob layer for model artifacts, RAG document stores, or general-purpose file storage.

### Services

No services are defined, detected, or planned at this time. The node is a clean slate — no systemd units, no Docker containers, no listening ports.

### Registration State

The node is marked `registered: false` in the inventory. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Until registration is complete, the telemetry collector (`lab-runner/telemetry_payload.py`) will not include it in live topology reports, and the node will appear as `unreachable` in drift calculations.

---

## Deployment & Wiring

### Bringing the Node Online

Because `worker-01` is diskless and unregistered, deployment involves several steps:

1. **Network Boot (PXE)** — The node must PXE-boot Alpine Linux from the network. This requires a DHCP/TFTP server on the lab network to serve the Alpine netboot image. The init system and kernel are loaded entirely into RAM.

2. **Inventory Registration** — Add the node's hardware details (IP, RAM, SSH port, FQDN) to `~/homelab-iac/inventory.json` under the `worker-01` key. This populates all `${INVENTORY.worker-01.*}` templates.

3. **Profile Render** — Run the IaC pipeline to render `profile_infra.yaml` with the new inventory values. The node's `registered` flag should be flipped to `true` once the node is reachable and verified.

4. **SSH Access** — Ensure the node's SSH port (defined in inventory) is open and that the cluster's management keys are authorized. The telemetry collector uses SSH to probe nodes for service detection.

### Ports & Services

Currently **no ports are defined**. When the `seaweedfs-volume` future role is activated, expect new service entries with associated ports and systemd units to be added to the `services.defined` block in `profile_infra.yaml`.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) will resolve once:

- The node is physically powered on and network-booted.
- SSH connectivity is confirmed.
- The telemetry collector successfully probes the node and updates `detected` state.

Until then, the node will appear in drift reports as a mismatch between operator intent and observed reality.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script reads `inventory.json`, merges node metadata (including role badges and expected services), and builds a topology JSON. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

Once services are defined in `profile_infra.yaml`, the telemetry script will automatically append them to the expected-services list during the next topology build.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. Essential for diskless nodes like `worker-01`. |
| **RAM** | Random Access Memory — volatile memory. A diskless node runs its entire OS and workloads in RAM; all state is lost on reboot. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (here, `profile_infra.yaml` and `inventory.json`) rather than manual configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name that uniquely identifies a node on the network (e.g., `worker-01.homelab.local`). |
| **SSH** | Secure Shell — a cryptographic network protocol for remote terminal access. Used by the telemetry collector to probe nodes. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard. SeaweedFS provides an S3-compatible interface. |
| **SeaweedFS** | An open-source distributed storage system designed for storing large amounts of small files. It provides S3-compatible object storage and is planned as a future role for `worker-01`. |
| **Drift** | The divergence between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Drift signals misconfiguration, downtime, or unapplied changes. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Services are defined as `.service` units managed by systemd. |
| **RAG** | Retrieval-Augmented Generation — an AI architecture pattern that combines a language model with a document retrieval system. Relevant to the cluster's broader purpose (e.g., `raphael-rag` on `agx-orin`). |
| **Telemetry** | Automated collection and reporting of metrics and state from infrastructure. Here, `telemetry_payload.py` gathers node status, service states,

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:43 AM EST.*
