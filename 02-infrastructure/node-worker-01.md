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

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's current bare state.

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at runtime from `inventory.json`. This is standard practice for diskless nodes whose hardware may change between reboots or PXE sessions.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` (Alpine Linux) |
| Init | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is also fully templated:

| Field | Source |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the formal onboarding handshake with the IaC control plane. Contrast this with `maynard-Z170N-Gaming-5` and `orin-nano`, which are both `registered: true`. Registration is a prerequisite for full telemetry collection, drift detection, and automated service management.

### Roles

| Phase | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. SeaweedFS is a distributed object store with an S3-compatible API. When activated, worker-01 would host volume servers contributing storage capacity to the cluster's object store layer. This role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Services

No services are defined, detected, or planned in the current YAML. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This is expected for a diskless worker — services are typically injected at boot time via PXE configuration or a provisioning script rather than declared statically in the profile.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, worker-01 relies on network boot infrastructure. The typical flow:

1. **PXE boot** — The node's NIC broadcasts a DHCP request, receives an IP, and downloads a bootloader (e.g., iPXE or PXELINUX).
2. **Alpine netboot** — The bootloader fetches an Alpine Linux kernel and initramfs over TFTP/HTTP.
3. **Root filesystem** — The node mounts a RAM-based root (tmpfs) or an NFS/iSCSI remote root. No local disk is required.
4. **Workload injection** — Post-boot, a provisioning script or orchestration layer deploys the intended workload (currently none defined).

### Telemetry & Discovery

The telemetry pipeline in `lab-runner/telemetry_payload.py` collects node state by reading `inventory.json` and merging metadata. For worker-01, the pipeline applies the default fallback:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

Since the node is `unreachable`, no live telemetry is collected. The `build_topology_json()` function reads from `INV_JSON` (the inventory file) and produces a topology snapshot. Worker-01 appears in this topology with its defined metadata but no runtime observations.

### Drift Resolution

Drift is currently `present` because the defined state says `active` but the detected state says `unreachable`. To resolve:

1. **Verify network connectivity** — Confirm the node is powered on and reachable on its assigned IP.
2. **Complete registration** — Set `registered: true` once the node is confirmed operational and onboarded into the IaC workflow.
3. **Re-run discovery** — Trigger the discovery pipeline to update `detected` fields. Once detection succeeds, drift should clear.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container
- Network connectivity to the SeaweedFS master server
- Sufficient RAM to buffer volume operations (diskless constraint)
- A systemd unit or equivalent service definition added to `services.defined`

This would be declared in `profile_infra.yaml` under `worker-01.services.defined` with a name, port, unit file, and state — following the same pattern used by `agx-orin`'s services (e.g., `qdrant` on port `6333`, `raphael-rag` on port `8002`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads its OS over the network during startup. |
| **IaC** | Infrastructure as Code — the practice of managing servers and networks through declarative config files (like YAML) instead of manual setup. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. "S3-compatible" means any system that speaks the same API. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a machine, e.g., `worker-01.lab.local`. |
| **Drift** | A mismatch between what you *intended* a system to look like (defined) and what it *actually* looks like (detected). Drift means something changed unexpectedly. |
| **TFTP** | Trivial File Transfer Protocol — a simple, lightweight file transfer protocol often used during network boot to deliver small files like bootloaders. |
| **tmpfs** | A temporary filesystem stored in RAM. Data is lost on reboot — ideal for diskless, stateless nodes. |
| **NFS** | Network

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:36 PM EST.*
