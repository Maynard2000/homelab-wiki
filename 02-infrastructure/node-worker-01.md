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
| Registered | `false` |

The `registered: false` flag means the node has not yet been formally onboarded into the cluster's discovery and telemetry pipeline. Until registration is set to `true`, the node will not appear in topology exports or automated health dashboards.

### Roles

| Phase | Role |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. SeaweedFS is a distributed object store with an S3-compatible API. When this role activates, `worker-01` will host volume servers that store chunks across the cluster, providing redundant, horizontally-scalable blob storage. Because the node is diskless, this would likely use RAM-backed volumes or network-attached storage — a design choice that trades capacity for simplicity and zero-disk-wear operation.

### Services

No services are currently defined, detected, or planned in the `services` block. The node is a blank slate. When services are added, they will follow the same declarative pattern used across the cluster (e.g., `agx-orin` defines `qdrant`, `raphael-rag`, and `llama-server` with explicit ports, systemd units, and states).

---

## Deployment & Wiring

### Registration & Discovery

The node is **not yet registered** (`registered: false`). To bring it online:

1. **Set `registered: true`** in `profile_infra.yaml` once the node is physically present and network-reachable.
2. **Populate `inventory.json`** with the node's real IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker version.
3. **Run discovery** so the telemetry pipeline can observe the node and populate `detected` fields.

### Drift Resolution

Drift is currently `present` because the defined state says `active` but the detected state says `unreachable`. This is expected for an unregistered node. Once the node is powered on, networked, and registered, discovery should reconcile the gap. If drift persists after registration, check:

- Network connectivity (PXE boot success, DHCP lease, DNS resolution)
- SSH accessibility on the configured port
- Telemetry agent deployment (the node needs a path to report back)

### Telemetry Integration

The cluster's telemetry pipeline (`lab-runner/telemetry_payload.py`) reads `inventory.json`, merges node metadata, and builds a topology JSON. The default role badge for a worker node is `WORKER` with purpose `"Cluster node."` and an empty `expected_services` list — which matches `worker-01`'s current configuration exactly. Once services are defined, the telemetry script will automatically append them to the expected-services list by reading the `services.defined` block from the profile.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect:

- A new service entry in `services.defined` with a SeaweedFS volume server unit and port
- Possible peer-discovery configuration to join the cluster's volume topology
- RAM-backed or network-backed storage configuration (since the node is diskless)
- Updated `expected_services` in telemetry to monitor the volume server's health

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from the network instead of a local disk. Essential for diskless nodes like `worker-01`. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. SeaweedFS provides an S3-compatible interface. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (observed) state of a node. Drift signals that reality has diverged from the operator's plan. |
| **Diskless** | A node with no local storage for the OS. It boots via network (PXE), runs in RAM, and discards all state on reboot. |
| **SeaweedFS** | An open-source distributed file system and object store with S3-compatible API, designed for small files at scale. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files rather than manual configuration. |
| **RAM-backed** | Using volatile memory (RAM) instead of persistent disk for storage. Faster and wear-free, but data is lost on power-off. |
| **Telemetry** | Automated collection of metrics and state from nodes, used for monitoring, drift detection, and topology mapping. |
| **Registered** | A flag indicating whether a node has been formally onboarded into the cluster's discovery and telemetry systems. Unregistered nodes are invisible to automation. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:32 PM EST.*
