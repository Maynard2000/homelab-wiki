# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data migration concerns.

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

Defined and detected states are in full alignment — no drift.

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments.

| Property | Source |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field resolves to an Alpine Linux netboot image. The init system is whatever the Alpine base image ships with (typically OpenRC). Docker availability is templated, suggesting container support is optional and may be toggled on as workloads demand it.

### Endpoint & Network Identity

The node's network identity is fully templated:

| Field | Template Variable |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

These values are resolved from `inventory.json` at render time, so the actual IP, port, and hostname are managed centrally rather than hardcoded in the profile.

### Services

The services arrays are all empty:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no planned services yet (the `seaweedfs-volume` role is listed under `roles.future`, not `services.future`).

This is consistent with a bare worker node: it provides raw compute capacity without hosting any daemons.

### Role Roadmap

| Phase | Role |
|---|---|
| Current (defined & detected) | diskless-alpine-worker |
| Future (planned) | seaweedfs-volume |

The `seaweedfs-volume` future role would transform `worker-01` from a generic compute node into a dedicated distributed storage volume server. SeaweedFS provides an S3-compatible object store with erasure-coding support, making it a natural fit for a diskless or RAM-backed node that needs to serve as ephemeral or replicated storage.

## Deployment & Wiring

### Telemetry & Discovery

The `lab-runner/telemetry_payload.py` script collects telemetry across all registered nodes. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty list)

The telemetry collector merges defined services from `profile_infra.yaml` into the expected-services list. Since `worker-01` has no defined services, the expected list remains empty. The topology JSON builder reads `inventory.json` and assembles a live or static snapshot of all nodes — `worker-01` appears with its templated endpoint and zero-service footprint.

### Drift Monitoring

The `state_semantics` block in `profile_infra.yaml` defines three states:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `worker-01`, defined and detected are both `active` with `drift: none`. This means the node is running exactly as the operator intends, with no configuration divergence.

### Cluster Context

`worker-01` sits alongside other cluster nodes:

| Node | Role | Key Services |
|---|---|---|
| `agx-orin` | tier-2-deep-strategist | qdrant, raphael-rag, llama-server |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | llama-server |
| `worker-01` | diskless-alpine-worker | *(none)* |

The cluster follows a tiered architecture: `maynard` handles fast tactical inference, `agx-orin` runs deeper strategic workloads with RAG and vector search, and `worker-01` provides elastic compute capacity. When the `seaweedfs-volume` role is activated, `worker-01` will add distributed object storage to the cluster's data layer.

### No Ports, No systemd Units, No Playbooks

Because `worker-01` runs no services, there are:

- **No ports** to open or firewall.
- **No systemd units** to enable or manage.
- **No Ansible playbooks** specifically targeting this node beyond generic provisioning.

Any future deployment of `seaweedfs-volume` would require new service definitions in `profile_infra.yaml`, corresponding systemd units, and likely a dedicated Ansible playbook for SeaweedFS volume server configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol for booting a machine over the network without a local disk. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object stores. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host. |
| **Drift** | The difference between defined (intended) state and detected (actual) state on a node. Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed object store that provides S3-compatible APIs with horizontal scalability and erasure coding. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that combines LLM inference with vector-search retrieval for grounded answers. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual configuration. |
| **OpenRC** | A dependency-based init system used by Alpine Linux, as opposed to systemd. |
| **Telemetry** | Automated collection of metrics and state data from running systems for monitoring and reporting. |
| **Erasure Coding** | A data protection method that breaks data into fragments with redundant pieces, allowing recovery without full replication. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:54 AM EST.*
