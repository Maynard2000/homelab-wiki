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

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in the profile. This means it has not yet completed its first successful discovery handshake or has been intentionally de-registered. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reporting.

### Services

The services array is empty across all three states:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — no runtime services observed (consistent with unreachable status).
- **Future:** `[]` — no planned services yet, though the `seaweedfs-volume` role hints at a future SeaweedFS volume server deployment.

### Role Roadmap

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role of `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would serve as a distributed storage volume node, complementing the cluster's compute-focused members.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The root filesystem is mounted as a tmpfs or overlay, meaning all writes are ephemeral. Configuration persistence — if needed — must come from remote sources (NFS, HTTP fetch at boot, or a configuration management pull).

### Telemetry & Discovery

The node is tracked by the lab-runner telemetry pipeline (`lab-runner/telemetry_payload.py`). The telemetry collector reads `inventory.json`, merges node metadata, and builds a topology JSON. Because `worker-01` is currently unreachable, its telemetry entry will show stale or missing data. The telemetry system uses a `WORKER` role badge by default for cluster nodes with no expected services, which matches this node's current profile.

### Drift Resolution

Drift is present because the defined state says `active` but the detected state says `unreachable`. To resolve:

1. **Verify network connectivity** — confirm the node is powered on and has a valid network boot path.
2. **Check inventory.json** — ensure the IP, SSH port, and FQDN are current and accurate.
3. **Re-run discovery** — once reachable, the discovery process should detect the `diskless-alpine-worker` role and update the detected state.
4. **Confirm registration** — flip `registered` to `true` once the node is consistently reachable.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect:

- A SeaweedFS volume server process running as a systemd unit.
- A defined service entry in `profile_infra.yaml` with a port and unit name.
- Persistent or semi-persistent storage requirements (volume data directory), which may conflict with the diskless model unless backed by remote storage or a dedicated data partition.

### Comparison with Cluster Peers

| Node | Role | Status | Drift |
|---|---|---|---|
| `agx-orin` | edge-ai-worker | unreachable | present |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | active | none |
| `orin-nano` | *(see profile)* | *(see profile)* | *(see profile)* |
| `worker-01` | diskless-alpine-worker | unreachable | present |

`worker-01` shares the unreachable/drift-present status with `agx-orin`, suggesting a possible cluster-wide discovery or network issue rather than a node-specific fault.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.lab.local`). |
| **S3** | Amazon Simple Storage Service — the de facto API standard for object storage; SeaweedFS provides an S3-compatible layer. |
| **tmpfs** | A temporary filesystem residing in RAM; data is lost on reboot. |
| **Drift** | A mismatch between the operator-defined desired state and the machine-detected actual state. |
| **Role badge** | A label assigned to a node describing its primary function in the cluster (e.g., `diskless-alpine-worker`). |
| **Telemetry** | Automated collection of runtime metrics and status from cluster nodes for monitoring and topology mapping. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage with horizontal scalability. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **Init system** | The first process started at boot (PID 1) that manages all other processes; commonly systemd or OpenRC on Alpine. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:30 PM EST.*
