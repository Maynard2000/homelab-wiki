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
| Status (detected) | unreachable |
| Drift | present |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | *(none)* |

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime.

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field likely resolves to an Alpine Linux netboot image. The init system and Docker fields are templated but not yet resolved in the profile — consistent with the node being unregistered and unreachable.

### Endpoint

| Field | Template |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

No concrete IP or FQDN is baked into the profile. These are resolved at render time from `inventory.json`, which also holds the `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`).

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (observed) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Services

The services block is empty across all three categories:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — no runtime services observed (node is unreachable).
- **Future:** `[]` — no planned services yet.

This contrasts with nodes like `agx-orin` (which defines `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server` on port `8080`). `worker-01` is intentionally blank — a clean slate.

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). In the homelab's topology model, registration means the node has been onboarded into discovery and telemetry collection. Until this flag is flipped to `true` and the node becomes reachable, it will not appear in live topology maps or telemetry payloads.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) reads `inventory.json`, merges node metadata, and builds a topology JSON. For `worker-01`, the default metadata assigns:

- `role_badge`: `WORKER`
- `purpose`: `Cluster node.`
- `expected_services`: `[]`

The script iterates over `services.defined` entries, extracting unit names or service names to populate `expected_services`. Since the list is empty, no service-level telemetry will be collected until services are defined.

### Bringing the Node Online

To resolve the current drift and activate `worker-01`:

1. **Network boot** — ensure PXE/DHCP infrastructure serves the Alpine netboot image to the node's MAC address.
2. **Inventory registration** — set `registered: true` in `profile_infra.yaml` and populate the `${INVENTORY.worker-01.*}` variables in `inventory.json`.
3. **Discovery** — once reachable, the discovery process should detect the `diskless-alpine-worker` role and update `roles.detected`.
4. **Service definition** — if the node is to run services (e.g., SeaweedFS volumes), add entries under `services.defined` with `name`, `port`, `unit`, and `state` fields, following the pattern used by other nodes.

### Drift Resolution

Drift is currently `present` because `status.defined` is `active` but `status.detected` is `unreachable`. Once the node boots and becomes discoverable, the detected status should flip to `active`, clearing drift. The `loaded_models` list is empty, which is expected for a non-inference worker.

### Port & Firewall Considerations

No ports are defined for `worker-01`. When the `seaweedfs-volume` role is activated, expect new ports for SeaweedFS volume server communication (typically `8080` for volume serving and `9333` for the master). These should be declared in `services.defined` with explicit `port` and `unit` fields, and firewall rules updated accordingly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.homelab.local`) identifying a specific host. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object storage. |
| **Drift** | A mismatch between operator-defined intent (`defined`) and machine-observed reality (`detected`). |
| **SeaweedFS** | An open-source distributed object storage system designed for high performance and scalability with small files. |
| **Diskless** | A node that boots and runs entirely from network-served images and RAM, with no persistent local storage. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three characters (e.g., PXE, S3, IaC). |
| **Telemetry** | Automated collection and transmission of data (metrics, logs, status) from remote nodes for monitoring. |
| **RAM** | Random Access Memory — volatile memory used for running processes; data is lost on power-off. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:12 AM EST.*
