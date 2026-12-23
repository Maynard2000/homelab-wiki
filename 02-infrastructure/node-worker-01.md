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

Hardware specs are templated through the inventory layer, meaning the actual values are resolved at deploy time from `inventory.json`:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

This templating approach keeps `profile_infra.yaml` portable — the same profile can describe different physical boards by swapping inventory values.

### Endpoint

| Field | Source |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Role(s) |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When `seaweedfs-volume` is activated, the node will host SeaweedFS volume server instances, contributing distributed object storage to the cluster.

### Services

Currently empty across all three states:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

No [systemd](/glossary#systemd) units, no [Docker](/glossary#docker) containers, no listening ports. The node is a blank slate.

---

## Deployment & Wiring

### Network Boot

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM. The boot process typically involves:

1. DHCP lease assignment (resolves IP from `${INVENTORY.worker-01.ip}`)
2. [PXE](/glossary#pxe) boot loader fetch
3. Alpine miniroot filesystem loaded into [tmpfs](/glossary#tmpfs)
4. Init system starts per `${INVENTORY.worker-01.init}`

### Telemetry Integration

The node is registered (`registered: true`) and appears in the inventory snapshot. The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects its status during discovery cycles. Since no services are defined, the `expected_services` list remains empty — the telemetry collector iterates `services.defined` entries looking for `unit` fields to build the expected-service list, but finds nothing to append.

### Drift Monitoring

Drift is calculated by comparing `defined` vs `detected` states. For worker-01:

- **Roles:** defined matches detected → no drift
- **Status:** both active → no drift
- **Services:** both empty → no drift

The `drift: none` status confirms the node is operating exactly as declared.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the deployment will require:

1. A new service entry in `services.defined` with the SeaweedFS volume unit name and port
2. Corresponding systemd or init configuration on the node
3. Update to `services.detected` after discovery confirms the service is running
4. Potential inventory updates for storage paths and replication targets

This would transform worker-01 from a generic compute resource into a storage-contributing node, adding S3-compatible object storage capacity to the cluster without requiring local persistent disks — [SeaweedFS](/glossary#seaweedfs) volumes would write to remote mounts or replicated peers.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network instead of local storage. |
| **S3** | Simple Storage Service — Amazon's object storage API, now a de facto standard for distributed object storage compatibility. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `worker-01.lab.local`). |
| **Drift** | The difference between operator-declared intent (`defined`) and machine-observed reality (`detected`). Zero drift means perfect alignment. |
| **tmpfs** | A temporary filesystem stored in RAM — fast but volatile; data is lost on reboot. |
| **SeaweedFS** | An open-source distributed object storage system designed for billions of files, offering S3-compatible APIs with horizontal scalability. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files for services. |
| **Telemetry** | Automated collection of metrics and status data from nodes for monitoring and drift detection. |
| **Inventory** | The authoritative JSON file (`inventory.json`) containing hardware specs, IPs, and credentials for all cluster nodes. |
| **Role badge** | A short label assigned to a node describing its primary function (e.g., `WORKER`, `diskless-alpine-worker`). |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative configuration files rather than manual setup. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:21 PM EST.*
