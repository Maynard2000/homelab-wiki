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

Hardware specs are templated from the inventory file (`~/homelab-iac/inventory.json`) via variable substitution in `profile_infra.yaml`:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

All values resolve at build time from the inventory snapshot (last captured `2026-12-03T13:50:21Z`). This indirection keeps the profile portable — the same YAML schema works whether worker-01 is a Raspberry Pi, a thin client, or a VM.

### Endpoint

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is registered (`registered: true`), meaning discovery and telemetry pipelines will include it in topology scans.

### Services

Currently empty across all three service states:

- **Defined:** `[]` — no services declared in intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no services planned yet (the `seaweedfs-volume` role is listed but has no associated service entries).

This is expected for a diskless worker. Services will be added here as workloads are assigned.

### Role Roadmap

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | `diskless-alpine-worker` |
| Future | `seaweedfs-volume` |

The `seaweedfs-volume` future role signals intent to run a [SeaweedFS](https://github.com/seaweedfs/seaweedfs) volume server, providing distributed, S3-compatible object storage. When activated, this would require updating the `services.future` block with the appropriate unit name and port.

---

## Deployment & Wiring

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects live telemetry and merges it with inventory metadata. For worker-01, the pipeline:

1. Reads the node entry from `inventory.json`.
2. Applies the default metadata fallback (`role_badge: WORKER`, `purpose: "Cluster node."`) since no explicit metadata overrides exist.
3. Scans `services.defined` for unit names — currently a no-op since the list is empty.
4. Outputs the node into `topology.json` for dashboard consumption.

### Drift Detection

The `state_semantics` block in `profile_infra.yaml` defines three layers:

- **Defined** — operator-authored intent (authoritative).
- **Detected** — machine-observed reality (read-only, refreshed by discovery).
- **Future** — planned work (excluded from drift calculations).

Worker-01 shows `drift: none`, meaning the detected state perfectly matches the defined state. This is the ideal outcome — the node is doing exactly what the operator declared it should do (nothing, for now).

### Adding Services

When a service is eventually assigned to worker-01, follow the pattern used by other nodes (e.g., `agx-orin`):

1. Add a service entry under `services.defined` with `name`, `port`, `unit`, and `state`.
2. After deployment, discovery will populate `services.detected` with the running state.
3. Verify drift remains `none` after the next telemetry cycle.

### Network Boot Considerations

As a diskless node, worker-01 depends on network infrastructure for boot. Key operational notes:

- **PXE/DHCP** must be available on the local segment to deliver the [Alpine Linux](/glossary#alpine-linux) netboot image.
- **RAM constraints** are critical — all workloads and the OS itself run in memory. The `memory_gb` spec from inventory should be treated as a hard ceiling.
- **No local persistence** means logs, state, and artifacts must be shipped off-node (e.g., to a remote syslog collector or object store) before reboot.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image via DHCP/TFTP before the OS loads. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing and retrieving objects. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | The difference between what an operator *declared* a system should look like (defined state) and what it *actually* looks like (detected state). Zero drift = perfect alignment. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files. It provides an S3-compatible API and is often used as a lightweight alternative to Ceph or MinIO. |
| **Telemetry** | Automated collection of metrics and status data from systems. In this homelab, `telemetry_payload.py` gathers node health and service states to build a live topology map. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word in a phrase (e.g., PXE, S3, FQDN). |
| **Init system** | The first process started at boot (PID 1) that manages all other processes. Common examples: `systemd`, `OpenRC` (used by Alpine Linux), `sysvinit`. |
| **Stateless / Diskless** | A stateless node retains no data between reboots. A diskless node has no local storage at all — it boots and runs entirely from network-delivered images and RAM.

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:32 AM EST.*
