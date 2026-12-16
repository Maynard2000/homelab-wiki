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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` DRY — a single source of truth for IPs, RAM, OS image, init system, and Docker availability.

| Spec | Source Template |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been onboarded into the active discovery loop — consistent with its `unreachable` detected status. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and show `drift: none` or clean detection.

### Role Roadmap

| Phase | Role | Notes |
|---|---|---|
| Defined (now) | diskless-alpine-worker | Stateless compute |
| Future (planned) | seaweedfs-volume | S3-compatible storage |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents operator intent for a later phase, not a current requirement.

### Services

The node has an empty service manifest across all three states:

- **Defined:** `[]` — no services declared
- **Detected:** `[]` — nothing observed (node unreachable)
- **Future:** `[]` — no planned services yet

This is expected for a diskless worker. When the `seaweedfs-volume` role is activated, service entries (likely a `seaweed-fuse` or `seaweed-volume` systemd unit with a dedicated port) will be added to the `future` block first, then promoted to `defined`.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The `init` and `docker` fields in the inventory template will specify whether the node uses OpenRC (Alpine default) or a Docker-in-Docker setup for containerized workloads.

### Bringing the Node Online

To resolve the current drift (`defined: active` vs. `detected: unreachable`):

1. **Verify physical/network connectivity** — confirm the node is powered and has a valid DHCP/PXE lease.
2. **Set `registered: true`** in `profile_infra.yaml` once the node is reachable, so discovery can begin polling it.
3. **Run discovery** — the telemetry pipeline (`lab-runner/telemetry_payload.py`) will pick up the node's role badge (`WORKER`) and expected services from the merged metadata. The `_merged_meta()` function reads `inventory.json` and overlays service definitions, building the topology JSON used by dashboards.
4. **Confirm role detection** — after successful boot, the detected roles should populate with `diskless-alpine-worker`.

### Telemetry Integration

The telemetry collector (`telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose string `"Cluster node."` for any node not explicitly overridden. It iterates over `services.defined` entries, extracting unit names or service names (skipping unresolved templates starting with `${`), and appends them to `expected_services`. For `worker-01`, this list is currently empty — no services to track.

### Playbook & IaC Path

All configuration changes for `worker-01` flow through:

- **`~/homelab-iac/inventory.json`** — hardware specs, IP, RAM, OS
- **`~/homelab-iac/profile_infra.yaml`** — roles, services, status semantics
- **Ansible playbooks** (in the `iac_repo`) — for provisioning, service deployment, and drift remediation

The `schema_version: '1.0'` and `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) in `profile_infra.yaml` ensure reproducibility. Any update to `worker-01`'s inventory values should be committed to `inventory.json` and re-rendered into the profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files rather than manual setup. |
| **DRY** | Don't Repeat Yourself — a design principle meaning each piece of knowledge should have a single authoritative source. |
| **Drift** | The mismatch between what's *defined* (intended state) and what's *detected* (actual observed state) on a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`). |
| **DHCP** | Dynamic Host Configuration Protocol — the network protocol that assigns IP addresses to devices automatically. |
| **Initramfs** | Initial RAM filesystem — a temporary root filesystem loaded into memory during boot, used by diskless nodes. |
| **OpenRC** | Alpine Linux's default init system — manages services and boot processes without systemd. |
| **SeaweedFS** | An open-source distributed file system providing S3-compatible object storage with horizontal scaling. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from the initial letters of a phrase (e.g., PXE, IaC). |
| **Telemetry

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:54 PM EST.*
