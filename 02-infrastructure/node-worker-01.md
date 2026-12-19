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

The `init` and `docker` fields are tracked but not yet populated with concrete values in the rendered profile. For a diskless Alpine node, the init system is typically **OpenRC** (Alpine's default) or **BusyBox init**, and Docker support would be needed if the node is to run containerised workloads.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is marked `registered: false`, meaning it has not yet been formally onboarded into the cluster's discovery and management plane. This is consistent with its `unreachable` detected status — the homelab's telemetry collector cannot reach it.

### Roles

| Phase | Role | Notes |
|---|---|---|
| Defined | `diskless-alpine-worker` | Current intent |
| Detected | *(none)* | No runtime observation |
| Future | `seaweedfs-volume` | Planned expansion |

The `seaweedfs-volume` future role would transform this node into a **SeaweedFS volume server**, contributing distributed object storage capacity to the cluster. SeaweedFS provides an S3-compatible API with erasure-coded or replicated storage, making it a natural fit for a diskless node that can pull its volume assignments from a master server over the network.

### Services

No services are currently defined, detected, or planned in the `services` block. This is expected for a bare worker node — services will be declared here once workloads are assigned. When services are added, they will follow the same schema used across the cluster:

```yaml
services:
  defined:
    - name: <service-name>
      port: '<port>'
      unit: <service>.service
      state: enabled
```

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on **network boot** (PXE/DHCP/TFTP or iPXE) to load its Alpine Linux kernel and initramfs into RAM. The provisioning flow is:

1. **DHCP** assigns an IP from `${INVENTORY.worker-01.ip}`.
2. **PXE/TFTP** serves the Alpine netboot image.
3. **Initramfs** mounts a tmpfs root and optionally fetches configuration via HTTP or SSH.
4. The node registers with the cluster's discovery layer (once `registered` is flipped to `true`).

### Registration & Discovery

The node is currently `registered: false`. To bring it online:

1. Set `registered: true` in `profile_infra.yaml` (or via the inventory source).
2. Ensure the node's IP and SSH port are reachable from the discovery/telemetry collector.
3. Run the telemetry pipeline (`lab-runner/telemetry_payload.py`) to confirm the node appears in topology output with its expected role badge (`WORKER`).

The telemetry collector reads `inventory.json`, merges node metadata, and produces a topology JSON. Until `worker-01` is reachable, it will appear in the topology with `unreachable` status and no detected services — exactly what the current drift flag reflects.

### Drift Resolution

Drift is present because the defined state says `active` but the detected state says `unreachable`. To resolve:

- **If the node should be online**: power it on, verify network boot, and confirm SSH connectivity. The next discovery cycle should flip `detected` to `active` and populate `roles.detected` with `diskless-alpine-worker`.
- **If the node is intentionally offline**: update the `defined` status to reflect reality, or accept the drift as a known gap until the node is redeployed.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container loaded at boot (via initramfs overlay or HTTP fetch).
- Network connectivity to the SeaweedFS master server for volume assignment and heartbeats.
- A declared service entry in `profile_infra.yaml` with the appropriate port and systemd/OpenRC unit.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of local storage. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. |
| **TFTP** | Trivial File Transfer Protocol — a lightweight protocol used during PXE boot to transfer small files like kernel images. |
| **iPXE** | An enhanced open-source PXE implementation that supports HTTP boot, scripting, and more flexible provisioning. |
| **Initramfs** | Initial RAM filesystem — a temporary root filesystem loaded into memory during boot, used before the real OS is available. |
| **Tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot, ideal for diskless nodes. |
| **Drift** | A mismatch between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a de facto standard for S3-compatible storage systems. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage with fast metadata lookups. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through declarative, machine-readable configuration files.

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:01 PM EST.*
