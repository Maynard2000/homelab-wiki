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

All hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details are resolved at deploy time from `inventory.json`. The known attributes are:

| Attribute | Value / Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` (Alpine Linux) |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the init system and Docker availability are critical to determine at provisioning time. Alpine typically uses **OpenRC** or **BusyBox init**, and Docker support would need to be explicitly included in the boot image.

### Endpoint

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`) in the inventory, which explains why discovery cannot reach it and why `detected` status is `unreachable`. Registration must be completed before the node will appear in automated telemetry or topology builds.

### Roles

| Phase | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none — node unreachable)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition from a generic compute worker to a dedicated **SeaweedFS** volume server. SeaweedFS provides S3-compatible object storage with erasure coding and replication — a natural fit for a diskless node that would mount remote or network-attached storage as its backing layer.

### Services

No services are currently defined, detected, or planned in the `services` block. The `future` services list is also empty, meaning any SeaweedFS service definition will need to be authored when that role is activated.

---

## Deployment & Wiring

### Registration & Discovery

The node's `registered: false` flag is the root cause of its unreachable status. To bring it online:

1. **Register in `inventory.json`** — populate the `worker-01` entry with a concrete IP, SSH port, and FQDN so that `${INVENTORY.worker-01.*}` templates resolve.
2. **Complete PXE/diskless boot** — ensure the Alpine netboot image is served and the node can mount its root filesystem over the network (NFS, iSCSI, or initramfs-based).
3. **Verify SSH reachability** — confirm the SSH port is open and the node accepts key-based authentication from the control plane.

### Telemetry Integration

Once registered, `lab-runner/telemetry_payload.py` will pick up the node during `build_topology_json()`. The function reads `inventory.json`, iterates over all nodes, and merges metadata via `_merged_meta()`. For worker-01, the default metadata applies:

- **Role badge:** `WORKER`
- **Purpose:** `"Cluster node."`
- **Expected services:** `[]` (empty, since `services.defined` is empty)

The telemetry pipeline also checks for service drift by comparing defined service units against detected ones. With no services defined, no service-level drift will be reported — only the node-level status drift (`defined: active` vs. `detected: unreachable`).

### Drift Resolution

Per `profile_infra.yaml` state semantics:

- **Defined** = operator-authored intent; authoritative.
- **Detected** = machine-observed reality; read-only, refreshed by discovery.
- **Future** = planned work; excluded from drift calculations.

Drift is present because the operator intends the node to be `active`, but discovery sees it as `unreachable`. Resolving drift requires bringing the node online and confirming it matches its defined role. The `future` role `seaweedfs-volume` does **not** contribute to drift — it is explicitly excluded from drift calculations per the schema.

### Network Ports

No ports are currently defined for worker-01. When the `seaweedfs-volume` role is activated, the following ports will likely be needed (based on SeaweedFS defaults):

| Service | Port | Purpose |
|---|---|---|
| SeaweedFS volume | 8080 | S3-compatible API |
| SeaweedFS filer | 8888 | Filer gRPC/HTTP |

These are not yet declared in the node's YAML and should be added to `services.defined` when the role transitions from `future` to `defined`.

### Playbook & Automation

No Ansible playbooks or systemd units are currently associated with worker-01. The Service Bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`) should be followed when defining the first service on this node. The SOP covers the standard process for declaring, deploying, and verifying services across the cluster.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. Essential for diskless nodes like worker-01. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. SeaweedFS provides an S3-compatible layer. |
| **SSH** | Secure Shell — a protocol for encrypted remote login to a machine. Used to manage cluster nodes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain. |
| **Drift** | A mismatch between what the operator *intends* (defined state) and what the machine *actually shows* (detected state). Drift signals misconfiguration or downtime. |
| **SeaweedFS** | An open-source distributed object storage system designed for billions of files. Provides S3-compatible APIs with horizontal scalability. |
| **OpenRC**

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:30 AM EST.*
