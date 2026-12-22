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

Hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`) via variable substitution:

| Spec | Value (template ref) |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved at boot time from the inventory snapshot (last captured `2026-12-03T13:50:21Z`). The Alpine Linux base image is intentionally minimal — no GUI, no unnecessary daemons — keeping the RAM footprint as low as possible.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

These are resolved from the central inventory at profile-compile time, keeping the YAML portable across [DHCP](/glossary#dhcp) changes.

### Services

| Category | Services |
|---|---|
| Defined | *(none)* |
| Detected | *(none)* |
| Future | *(none)* |

No systemd units, containers, or network listeners are declared. The node is a blank slate. When services are eventually assigned, they will follow the cluster's standard pattern: a named service entry with `port`, `unit`, and `state` fields, as seen on `agx-orin` (e.g., `qdrant.service` on port `6333`).

### Role Roadmap

| Phase | Role | Purpose |
|---|---|---|
| Current | diskless-alpine-worker | Bare compute, stateless |
| Future | seaweedfs-volume | Distributed S3-compatible object storage |

The `seaweedfs-volume` future role would transform worker-01 into a storage node running SeaweedFS volume servers. This is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml` — only `defined` and `detected` roles are compared for drift.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, worker-01 relies on network boot infrastructure (PXE/DHCP/TFTP or iPXE) to load its Alpine Linux kernel and initramfs into RAM. The specific boot mechanism is not detailed in the current inventory, but the node's `registered: true` status confirms it is discoverable on the network and reachable via SSH once booted.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node data and merges it with metadata from `_merged_meta()`. For worker-01, the pipeline:

1. Reads the node entry from `inventory.json`.
2. Applies the default metadata: `role_badge: "WORKER"`, `purpose: "Cluster node."`, `expected_services: []`.
3. Iterates over `services.defined` to build the expected services list — which is empty for worker-01.
4. Outputs the node into `topology.json` alongside all other cluster nodes.

This means worker-01 appears in cluster topology dashboards as an active worker with zero services, making it easy to spot if it drops off the network or fails to report.

### Drift Monitoring

The cluster uses a three-state model defined in `profile_infra.yaml`:

- **Defined** — operator-authored intent (authoritative).
- **Detected** — machine-observed reality (read-only, refreshed by discovery).
- **Future** — planned work (excluded from drift calculations).

For worker-01, `defined` and `detected` both report `active` with role `diskless-alpine-worker`, yielding `drift: none`. If the node were to come up with unexpected services or a different role, drift would be flagged.

### Playbooks & Automation

No Ansible playbooks or systemd units are currently associated with worker-01 in the canonical files. When the `seaweedfs-volume` role is activated, deployment will likely involve:

- A provisioning playbook to configure the [SeaweedFS](/glossary#seaweedfs) volume server.
- A systemd unit (or container) declared in `profile_infra.yaml` under `services.defined`.
- Port and unit registration so the telemetry pipeline can verify the service is running.

Until then, worker-01 remains a ready-to-assign compute resource with no active workloads.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image via DHCP and TFTP. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same API for storing and retrieving files. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution over a network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol often used during network boot to deliver kernel images. |
| **iPXE** | A modern open-source network boot firmware that extends PXE with scripting and HTTP boot support. |
| **Drift** | A mismatch between what the operator *intends* a node to look like (`defined`) and what the node *actually* looks like (`detected`). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed storage system designed for massive scale, providing S3-compatible object storage and a POSIX-like file system. |
| **Init system** | The first process started at boot (PID 1) that manages all other processes. Common examples: `systemd`, `

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:10 AM EST.*
