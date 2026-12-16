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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — the YAML declares *what* a node has, while `inventory.json` supplies *which specific hardware* fills those slots.

| Spec Key | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the `os` field will reference an Alpine Linux netboot image. The `init` system is likely OpenRC (Alpine's default), not systemd, which affects how services are managed if any are added later.

### Endpoint & Network Identity

The node's network identity is also fully templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The `registered: false` flag means the node has **not yet been onboarded** into the cluster's discovery and telemetry pipeline. It exists in the IaC profile as a declaration of intent, but no live agent or exporter is reporting back.

### Role Definitions

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume server instances, contributing distributed object storage capacity to the cluster.

### Services

The services arrays are empty across all three states:

- **Defined:** `[]` — no services declared
- **Detected:** `[]` — none observed (node unreachable)
- **Future:** `[]` — no planned services beyond the SeaweedFS role

This is consistent with a diskless worker: it provides raw compute, not persistent daemons. Any workload would be injected at boot time or via orchestration.

---

## Deployment & Wiring

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script builds topology JSON from `inventory.json`. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `"Cluster node."`
- **Expected services:** `[]` (empty list)

The script iterates over each node's `services.defined` entries, extracting unit names or service names to populate `expected_services`. Since `worker-01` has no defined services, its expected-services list remains empty. This means the telemetry collector will not flag missing services as alerts — it simply expects nothing running.

### Drift Detection

Drift is calculated by comparing `defined` vs. `detected` states. For `worker-01`:

- **Defined status:** `active` (operator intent)
- **Detected status:** `unreachable` (discovery probe failed)
- **Drift:** `present`

The node is declared active in IaC but cannot be reached. This could mean the node is powered off, has no network connectivity, or has not yet completed PXE boot. Because `registered: false`, the node may not have a monitoring agent installed, making it invisible to discovery scans.

### Onboarding Path

To bring `worker-01` online and resolve drift:

1. **Network boot** — ensure PXE/DHCP infrastructure serves the Alpine netboot image to the node's MAC address.
2. **Inventory registration** — set `registered: true` in the node's profile once the node is reachable.
3. **Endpoint validation** — confirm SSH connectivity on the templated port.
4. **Telemetry hookup** — deploy a lightweight exporter or agent so `telemetry_payload.py` can collect live data.
5. **Role activation** — once stable, the `diskless-alpine-worker` role should appear in `detected` roles, clearing drift.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` future role is activated, the node would run SeaweedFS volume server processes. This would require:

- Sufficient RAM for volume caching (diskless nodes rely on memory for data buffers)
- Network-attached or distributed storage backends
- A new service entry in `services.defined` with the appropriate port and unit name
- Telemetry updates to reflect the new expected service

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **IaC** | Infrastructure as Code — the practice of declaring server configs, roles, and services in version-controlled files (like YAML) rather than configuring machines by hand. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, e.g., `worker-01.homelab.local`. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. SeaweedFS provides an S3-compatible layer. |
| **Drift** | The gap between what the operator *declared* (defined state) and what the machine *actually shows* (detected state). Drift means the two disagree. |
| **Diskless** | A machine with no local storage drive. It boots and runs entirely from RAM, fetching its OS image over the network. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution commonly used in containers and diskless setups due to its tiny footprint (~5 MB netboot image). |
| **OpenRC** | Alpine's default init system — the process that starts and manages services at boot. An alternative to systemd. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files. Provides S3-compatible object storage. |
| **Telemetry**

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:30 PM EST.*
