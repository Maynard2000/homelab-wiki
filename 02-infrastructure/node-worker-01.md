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

Hardware specs are templated through the inventory variable system (`${INVENTORY.worker-01.*}`), meaning the actual model, RAM, OS, init system, and Docker availability are resolved at deploy time from `~/homelab-iac/inventory.json`. This keeps `profile_infra.yaml` portable across heterogeneous hardware revisions.

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise inventory-driven:

| Field | Source Variable |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| **Defined** | `diskless-alpine-worker` |
| **Detected** | `diskless-alpine-worker` |
| **Future** | `seaweedfs-volume` |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When `seaweedfs-volume` is activated, the node will host a SeaweedFS volume server, contributing distributed object storage to the cluster.

### Services

All three service lists are empty:

- **Defined:** `[]` — no services are declared in intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no services are pre-planned beyond the role change.

This is expected for a diskless worker. Services will be added when workloads are assigned.

---

## Deployment & Wiring

### Registration

The node is registered (`registered: true`) in the cluster inventory. Registration means the discovery pipeline can reach it and report telemetry back to `lab-runner/telemetry_payload.py`.

### Telemetry Integration

The telemetry pipeline collects node state and builds a topology JSON. For worker-01, since no services are defined, the `expected_services` list remains empty. The pipeline's default metadata — role badge `WORKER`, purpose `"Cluster node."` — applies because no explicit metadata overrides exist for this node.

### Drift Monitoring

Drift is calculated by comparing `defined` vs. `detected` states. Currently both show `active` status and the `diskless-alpine-worker` role, yielding **drift: none**. Any divergence — a role change, unexpected service, or status mismatch — would surface here.

### Planned Expansion: SeaweedFS

When the `seaweedfs-volume` future role is promoted to defined, the following changes are expected:

1. **Role update** in `profile_infra.yaml` — move `seaweedfs-volume` from `future` to `defined`.
2. **Service declaration** — add a [SeaweedFS](/glossary#seaweedfs) volume server entry with its port and systemd unit.
3. **Storage provisioning** — configure remote or ephemeral storage mounts suitable for a diskless node.
4. **[Drift](/glossary#drift) baseline reset** — after deployment, detected state should converge to the new defined state.

### No Systemd Units or Playbooks Currently

Because no services are defined, there are no systemd units, [Ansible](/glossary#ansible) playbooks, or port mappings to document for worker-01 at this time. These will appear once workloads are assigned.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. A "S3-compatible" store speaks the same protocol, allowing tools written for AWS to work locally. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | The difference between what the operator *intends* (defined state) and what the machine is *actually doing* (detected state). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files. It provides an S3-compatible API and is commonly used in homelabs for object storage. |
| **Diskless** | A node with no local boot disk. It loads its operating system into RAM over the network, meaning all state is lost on reboot unless explicitly persisted elsewhere. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Its small footprint makes it ideal for diskless and container workloads. |
| **Telemetry** | Automated collection of data from remote systems — in this case, node status, running services, and loaded models — fed into the cluster's topology dashboard. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Services are defined as `.service` unit files that systemd starts, stops, and monitors. |
| **Ansible Playbook** | A YAML file that describes automation tasks — installing packages, configuring services, deploying code — executed against target nodes in a defined order. |
| **Inventory (inventory.json)** | The central JSON file in `~/homelab-iac` that stores per-node variables like IP addresses, RAM, OS details, and SSH ports. All `${INVENTORY.*}` references resolve from this file. |
| **Role Badge** | A short label assigned to a node describing its primary function (e.g., `WORKER`, `diskless-alpine-worker`). Used for grouping and display in dashboards. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:25 AM EST.*
