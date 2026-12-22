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

Hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`), keeping the profile declarative and environment-agnostic:

| Spec | Value (template) |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details like storage controllers are irrelevant — the OS image lives in RAM, and any persistent data is handled externally. The `init` and `docker` fields are resolved at inventory-snapshot time (current snapshot: `2026-12-03T13:50:21Z`).

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All endpoint values are resolved from the central inventory. This means the node's IP, [SSH](/glossary#ssh) port, and fully-qualified domain name are managed in a single source of truth rather than hardcoded in the profile.

### Services

| Category | Services |
|---|---|
| Defined | *(none)* |
| Detected | *(none)* |
| Future | *(none)* |

The empty service lists confirm worker-01 is a **blank-slate compute resource**. No systemd units, no containers, no listening ports. This contrasts sharply with nodes like `agx-orin` (running qdrant, raphael-rag, and llama-server) or `maynard-Z170N-Gaming-5` (running llama-server with qwen2.5-coder-7b).

### Role Roadmap

| Phase | Role | Notes |
|---|---|---|
| Current | diskless-alpine-worker | Stateless compute |
| Future | seaweedfs-volume | Distributed object storage |

The `seaweedfs-volume` future role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. When activated, this would transform worker-01 into a SeaweedFS volume server node, contributing S3-compatible object storage to the cluster.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, worker-01 relies on **network boot** ([PXE](/glossary#pxe) boot or equivalent) to load its [Alpine Linux](/glossary#alpine-linux) image into [RAM](/glossary#ram). The deployment flow is:

1. **PXE/DHCP** — the node requests an IP and boot image on power-on.
2. **TFTP/HTTP boot** — Alpine's netboot image is served to the node.
3. **RAM-only runtime** — the OS runs entirely in memory; no local disk is written.
4. **Remote storage mount** — any persistent data needs are met via network-attached storage ([NFS](/glossary#nfs), iSCSI, or [SeaweedFS](/glossary#seaweedfs) once the future role activates).

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node state and merges it with metadata. For worker-01, the pipeline:

- Reads the node's entry from `inventory.json`
- Applies the default metadata: `role_badge: "WORKER"`, `purpose: "Cluster node."`, `expected_services: []`
- Builds the topology JSON for dashboard consumption via `build_topology_json()`

Since no services are defined, the `expected_services` list remains empty — no unit-name resolution or port-matching occurs.

### Drift Monitoring

The `profile_infra.yaml` state semantics define three layers:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

For worker-01, defined and detected are identical (`active` / `diskless-alpine-worker`), yielding `drift: none`. The discovery pipeline confirms the node is reachable and its runtime state matches intent.

### Playbook & IaC Context

Worker-01 is managed through the `homelab-iac` repository (`~/homelab-iac`). Its profile lives in `profile_infra.yaml` under the `nodes` key. Any future service bringup (e.g., activating the `seaweedfs-volume` role) would follow the **Service Bringup Standard Operating Procedure** documented in `homelab-iac/docs/runbooks/service-bringup-sop.md`, which governs how new services are defined, deployed, and verified across the cluster.

### Ports

No ports are currently open or configured on worker-01. When the SeaweedFS volume role is activated, standard SeaweedFS volume server ports (typically `8080` for volume, `9333` for master) would be registered in the `services.defined` block with corresponding systemd unit names.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local storage device. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network automatically. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol often used during network boot to deliver boot images. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a de facto standard for S3-compatible storage systems. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name that specifies a node's exact location in the DNS hierarchy. |
| **Drift** | The difference between an operator's declared intent (`defined`) and what a machine is actually running (`detected`). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system that provides S3-compatible object storage, H

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:02 AM EST.*
