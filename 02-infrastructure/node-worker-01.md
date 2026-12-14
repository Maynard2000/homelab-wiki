# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data migration concerns.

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

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs or hardware details.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been formally onboarded into the cluster's discovery and management pipeline. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reporting.

### Services

No services are defined, detected, or planned in the current profile. The `services` block is empty across all three tiers:

- **defined:** `[]`
- **detected:** `[]`
- **future:** `[]`

When services are eventually added, they will follow the homelab convention seen on other nodes: each service entry specifies a `name`, `port`, `unit` (systemd unit file), and `state` (`enabled` or `on-demand`). The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically pick up any new service definitions and include them in topology reports.

### Role Roadmap

| Tier | Role | Notes |
|---|---|---|
| Defined | diskless-alpine-worker | Current intent |
| Detected | *(none)* | Node unreachable |
| Future | seaweedfs-volume | Planned S3 storage |

The `seaweedfs-volume` future role would transform this node from a generic compute worker into a dedicated distributed storage node. SeaweedFS provides S3-compatible object storage with erasure coding and replication — a natural fit for a diskless node that could mount remote volumes or use RAM-backed storage tiers.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM. The provisioning flow:

1. **PXE boot** — the node's NIC requests an IP via DHCP and fetches a boot image from the PXE server.
2. **Initramfs load** — Alpine's minimal initramfs loads into RAM; no local disk is touched.
3. **Service registration** — once booted, the node should register with the cluster's discovery system. Currently this step has not completed (`registered: false`, `detected: unreachable`).

### Resolving Drift

The drift between `defined: active` and `detected: unreachable` needs resolution. Steps:

1. **Verify network connectivity** — confirm the node can reach the PXE server and cluster network.
2. **Complete registration** — set `registered: true` in `profile_infra.yaml` once the node is operational.
3. **Confirm discovery** — ensure the telemetry collector can reach the node's SSH endpoint (`${INVENTORY.worker-01.ssh_port}`).
4. **Re-run discovery** — the `detected` fields should populate on the next discovery cycle.

### Ports & systemd

No ports or systemd units are currently configured. When services are added, they will be defined in `profile_infra.yaml` under the node's `services.defined` block with explicit `port` and `unit` fields, following the pattern used by `agx-orin` (e.g., `qdrant.service` on port `6333`, `llama-server.service` on port `8080`).

### Playbooks & Automation

The node's configuration is managed through `~/homelab-iac/`. Any Ansible playbooks or automation targeting `worker-01` will reference its endpoint via the templated variables. The telemetry system (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` with purpose `"Cluster node."` and expects no services — consistent with the current empty service list.

### Integration with Cluster Topology

The `build_topology_json()` function in the telemetry pipeline reads `inventory.json` and merges node metadata. Until `worker-01` is reachable, it will appear in topology reports as unreachable with no detected roles or services. Once online, it will contribute to the cluster's capacity picture.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local storage device. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object storage systems. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.homelab.local`). |
| **Drift** | A mismatch between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). Indicates configuration divergence. |
| **Diskless** | A node with no local storage for the OS; it boots entirely over the network and runs in RAM. |
| **SeaweedFS** | An open-source distributed object storage system designed for high performance and horizontal scalability, with S3-compatible API support. |
| **systemd unit** | A service definition file used by systemd (the init system on most Linux distros) to manage processes, e.g., `qdrant.service`. |
| **Init system** | The first process started at boot that manages all other processes. Common options: systemd, OpenRC (used by Alpine), sysvinit. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Telemetry** | Automated collection and reporting of node status, services, and metrics for monitoring and drift detection. |
| **RAM-backed** | Data stored in volatile memory (

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:12 AM EST.*
