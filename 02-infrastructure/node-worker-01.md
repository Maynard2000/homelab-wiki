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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative profile.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS image is delivered via network boot. Alpine Linux is the chosen base — its ~5 MB minimal ISO footprint and musl-based userspace make it ideal for RAM-only operation. The `init` and `docker` fields are templated, indicating the operator can swap between OpenRC and Docker-initscript depending on workload requirements.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The node is **not registered** in the cluster's authoritative registry. This means it has not completed initial onboarding — it won't appear in telemetry collection, service discovery, or automated drift reconciliation until registration is performed.

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. SeaweedFS is a distributed object store with S3-compatible APIs. When activated, this node would hold volume servers contributing storage capacity to the cluster's object layer — a natural fit for a diskless node that can pull its volume assignments from a central master.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This is consistent with the node's current unreachable state — it is provisioned but not yet operational.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on PXE boot (or equivalent network boot mechanism) to load its Alpine Linux image into RAM. The provisioning flow is:

1. **PXE request** — node broadcasts DHCP, receives boot image URL.
2. **Kernel + initramfs load** — Alpine netboot image loads entirely into RAM.
3. **Registration** — node must be registered (`registered: true`) in the cluster inventory to be recognized by discovery and telemetry.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and service states. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

Since the node is unreachable, no telemetry is collected. The `build_topology_json()` function reads `inventory.json` and merges live telemetry — `worker-01` will appear in the topology with zero detected services until it comes online.

### Drift Resolution

Drift is currently **present** because the defined state says `active` but the detected state says `unreachable`. To resolve:

1. **Power on / network-boot** the node.
2. **Verify SSH reachability** on the templated port.
3. **Run discovery** to update the `detected` fields in `profile_infra.yaml`.
4. **Confirm registration** — flip `registered` to `true` once the node is operational.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container.
- Network connectivity to the SeaweedFS master node.
- A systemd unit or init script to start the volume server on boot.
- Port configuration added to `services.defined` in `profile_infra.yaml`.

This would transform `worker-01` from a bare compute resource into a storage-contributing node, adding horizontally-scalable object storage to the cluster.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. "S3-compatible" means any system that speaks the same HTTP API for storing and retrieving objects. |
| **SSH** | Secure Shell — a protocol for encrypted remote login to a machine. Used here for discovery and management. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | The gap between what the operator *defined* (intent) and what the machine *actually* shows (reality). Drift means the system has diverged from its declared configuration. |
| **SeaweedFS** | An open-source distributed file system and object store. It provides S3-compatible APIs and is designed for storing large amounts of small files across many servers. |
| **RAM-only / Diskless** | A node that runs entirely from volatile memory with no local disk. All state is lost on reboot, which simplifies maintenance but requires external storage for persistence. |
| **Init system** | The first process started at boot (PID 1) that manages all other processes. Common options include systemd, OpenRC, and Docker's init scripts. |
| **Telemetry** | Automated collection of metrics and state data from machines — here, used to detect which services are running and whether nodes are reachable. |
| **IaC** | Infrastructure as Code — the practice of declaring infrastructure (servers, services, networks) in version-controlled config files rather than configuring machines by hand. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:15 PM EST.*
