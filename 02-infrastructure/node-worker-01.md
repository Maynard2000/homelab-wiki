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

Hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`) via variable substitution:

| Spec | Value (template) |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved at boot time from the inventory snapshot (`2026-12-03T13:50:21Z`). The `init` and `docker` fields are tracked but not yet populated with concrete values in the canonical profile — consistent with a node that has not yet been assigned persistent workloads.

### Endpoint

| Field | Template |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The endpoint is registered (`registered: true`) and resolvable through the inventory, meaning discovery and telemetry can reach the node.

### Services

| Category | Services |
|---|---|
| Defined | *(none)* |
| Detected | *(none)* |
| Future | *(none)* |

No systemd units, containers, or network listeners are declared or observed. The telemetry collector (`telemetry_payload.py`) iterates `services.defined` to build the `expected_services` list — for worker-01 this yields an empty set, so the node contributes no service-level health signals.

### Role Roadmap

| Phase | Role | Purpose |
|---|---|---|
| Current | `diskless-alpine-worker` | Stateless compute |
| Future | `seaweedfs-volume` | Distributed object storage |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, worker-01 would run a SeaweedFS volume server, providing S3-compatible object storage across the cluster.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, worker-01 relies on network boot (PXE/iPXE) to load [Alpine Linux](/glossary#alpine-linux) into [RAM](/glossary#ram). The provisioning flow:

1. **[PXE](/glossary#pxe) boot** — the node's NIC requests an address and fetches a boot image via TFTP/HTTP.
2. **RAM disk load** — Alpine's `modloop` loads into memory; no local disk is written.
3. **Inventory registration** — the node appears in `inventory.json`, making it visible to `profile_infra.yaml` and the telemetry pipeline.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects live telemetry from all registered nodes. For worker-01:

- **Role badge**: defaults to `WORKER` (no explicit metadata override).
- **Purpose**: defaults to `"Cluster node."`
- **Expected services**: empty list — no service health checks are performed.

The topology JSON (`build_topology_json()`) includes worker-01 as a node entry with its current status, enabling dashboard and drift-detection tooling to track it.

### Drift Detection

Drift is calculated by comparing `roles.defined` vs. `roles.detected` and `services.defined` vs. `services.detected`. For worker-01, all pairs match — **drift is `none`**. This means the node's runtime state exactly reflects operator intent.

### Future Deployment: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the deployment would involve:

1. Adding a `seaweedfs` service entry under `services.defined` with the appropriate port and systemd unit.
2. Configuring the volume server to use remote/ephemeral storage backends.
3. Updating `profile_infra.yaml` to move `seaweedfs-volume` from `future` to `defined`.
4. Ensuring the telemetry pipeline picks up the new service for health monitoring.

No [Ansible](/glossary#ansible) playbooks or [systemd](/glossary#systemd) units are currently wired for this node — it remains in a ready-but-idle state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local storage device. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object storage systems like SeaweedFS. |
| **TFTP** | Trivial File Transfer Protocol — a lightweight file transfer protocol often used during PXE boot to deliver initial boot files. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a node on the network. |
| **Drift** | The difference between operator-defined intent (`defined`) and machine-observed reality (`detected`). Zero drift means the node matches its expected configuration. |
| **SeaweedFS** | An open-source distributed object storage system designed for handling large amounts of data with high throughput, offering an S3-compatible API. |
| **Modloop** | An Alpine Linux mechanism that loads kernel modules into a RAM-based block device, enabling diskless operation. |
| **iPXE** | A modern open-source firmware implementation of PXE that supports HTTP boot and more advanced networking features. |
| **RAM disk** | A portion of RAM treated as a block device, used here as the root filesystem for the diskless node. |
| **Telemetry** | Automated collection and reporting of metrics and state from nodes, used for monitoring, drift detection, and topology mapping. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:07 PM EST.*
