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

Hardware specs are templated through the inventory system, pulling values from `inventory.json` at render time:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

This templating approach keeps `profile_infra.yaml` DRY — actual values live in the inventory file and are injected during profile rendering. For a diskless Alpine node, the init system is typically **OpenRC** (Alpine's default) rather than systemd, and Docker availability depends on whether the node is intended to run containerized workloads.

### Endpoint

| Field | Source |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is registered (`registered: true`) and discoverable by the telemetry pipeline. Its endpoint is resolved through the same inventory variable system used by all cluster nodes, ensuring consistent addressing across the fabric.

### Services

The services block is intentionally empty across all three states:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no planned services yet (though the `seaweedfs-volume` role hints at future work).

This contrasts sharply with nodes like `agx-orin` (three services: qdrant, raphael-rag, llama-server) or `maynard-Z170N-Gaming-5` (llama-server). Worker-01 is a blank slate.

### Role Trajectory

| State | Role(s) |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role of `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this would transform worker-01 from a generic compute node into a **distributed storage volume server**, likely using [SeaweedFS](https://github.com/seaweedfs/seaweedfs) to provide S3-compatible object storage across the cluster.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, worker-01's deployment path differs from persistent-storage nodes:

1. **[PXE](/glossary#pxe) boot** — the node fetches its kernel and [initramfs](/glossary#initramfs) over the network at power-on.
2. **RAM-only root** — [Alpine Linux](/glossary#alpine-linux) loads into a [tmpfs](/glossary#tmpfs) root filesystem. No local disk is written to.
3. **Remote config injection** — any configuration ([SSH](/glossary#ssh) keys, network setup, workload manifests) is delivered via network mechanisms ([DHCP](/glossary#dhcp) options, [TFTP](/glossary#tftp), or a configuration server).
4. **Ephemeral state** — on reboot, all runtime state is lost. This is by design.

### Telemetry Integration

Worker-01 participates in the cluster's telemetry pipeline. The `telemetry_payload.py` script:

- Reads the inventory JSON to enumerate nodes.
- Merges metadata from `profile_infra.yaml` (roles, services, status).
- For nodes without explicit metadata, applies the default: `role_badge: "WORKER"`, `purpose: "Cluster node."`, `expected_services: []`.
- Builds a topology JSON with live telemetry collection when invoked with `--live`.

Worker-01's empty services list means the telemetry pipeline will report it as a bare node with no expected service units — useful for capacity planning and drift detection.

### Drift Detection

The cluster uses a **defined vs. detected** model:

- **Defined** = operator-authored intent in `profile_infra.yaml` (authoritative).
- **Detected** = machine-observed reality, refreshed by discovery scans (read-only).

Worker-01 shows `drift: none`, meaning the discovery process confirms the node is running exactly what the operator declared: an active diskless Alpine worker with no services. Any future service deployment would need to be declared in the `defined` block first, then verified by discovery moving to `detected`.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the expected changes to `profile_infra.yaml` would include:

- Adding a `seaweedfs` entry under `services.defined` with a port (typically `8080` for volume server) and a systemd/OpenRC unit.
- Updating `roles.defined` to include `seaweedfs-volume`.
- Potentially configuring replication factors and storage paths (which, for a diskless node, would need to be RAM-backed or network-mounted).

This would require careful planning since a diskless node's RAM-backed storage is volatile — data loss on reboot. The seaweedfs role may imply that worker-01 will be re-provisioned with persistent storage, or that it will serve as a cache/replica layer where data durability is handled by other cluster nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads its OS image at startup. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard for storing files via HTTP. "S3-compatible" means a system speaks the same API. |
| **RAM** | Random Access Memory — fast, volatile memory. Data is lost when power is removed. Diskless nodes run entirely from RAM. |
| **tmpfs** | A temporary filesystem that lives in RAM. Used as the root filesystem on diskless nodes. |
| **OpenRC** | Alpine Linux's default init system — manages services and boot processes. Lighter than systemd. |
| **systemd** | The init system used by most modern Linux distributions. Manages services, logging, and boot. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:10 PM EST.*
