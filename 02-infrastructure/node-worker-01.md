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

Hardware specs are templated via the inventory system, pulling from `inventory.json` at runtime:

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

The use of variable interpolation means the node's hardware profile is **not hardcoded** in `profile_infra.yaml`. This is intentional for a diskless node — the same profile entry can describe physically different machines that PXE-boot the same Alpine image, keeping the IaC definition stable across hardware swaps.

### Endpoint

Network identity is also templated:

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

This means the node's address is managed in `inventory.json` and injected at profile-render time, consistent with the cluster-wide pattern used by `agx-orin`, `maynard-Z170N-Gaming-5`, and `orin-nano`.

### Services

The services block is empty across all three states:

- **Defined:** `[]` — no operator-intended services.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no planned services yet (though the `seaweedfs-volume` role hints at what's coming).

Because no services are defined, the telemetry pipeline's service-merging logic (`_merged_meta()` in `telemetry_payload.py`) will fall through to the default: `expected_services: []`. No systemd units, no port listeners, no model loads.

### Role Roadmap

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. This means the cluster won't flag a drift alert until `seaweedfs-volume` is actually deployed and detected.

---

## Deployment & Wiring

### Network Boot

As a diskless node, `worker-01` relies on network boot infrastructure (PXE/DHCP/TFTP or similar) to load its Alpine Linux image into RAM. The specific boot mechanism is not detailed in the current IaC files, but the node's registration (`registered: true`) confirms it is discoverable on the network and reachable via SSH on the templated port.

### Telemetry Integration

The node participates in the cluster's telemetry pipeline. `telemetry_payload.py` collects live data and merges it with the inventory and threshold configs. For `worker-01`, the pipeline will:

1. Read the node entry from `inventory.json`.
2. Apply the default metadata (`role_badge: WORKER`, `purpose: "Cluster node."`).
3. Merge any defined services (currently none) into `expected_services`.
4. Build the topology JSON for dashboard consumption.

### Drift Monitoring

The `status.drift: none` field confirms that the discovery agent's observations match the operator's intent. For a diskless node, drift would manifest as:

- **Role mismatch** — detected role differs from `diskless-alpine-worker`.
- **Unexpected services** — a service appears in `detected` but not in `defined`.
- **Status divergence** — defined says `active` but detected says `inactive`.

None of these conditions are currently present.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, the node will likely gain:

- A [SeaweedFS](/glossary#seaweedfs) volume server process ([systemd](/glossary#systemd) unit or init script).
- A listening port for S3-compatible [API](/glossary#api) traffic.
- Updated `services.defined` entries in `profile_infra.yaml`.
- Corresponding `services.detected` entries once the service is running.

The deployment would follow the cluster's standard **Service Bringup SOP** (`homelab-iac/docs/runbooks/service-bringup-sop.md`), which governs how new services are registered, tested, and promoted from `future` to `defined` state.

### Comparison with Cluster Peers

| Node | Role | Services |
|---|---|---|
| `agx-orin` | edge-ai-worker | qdrant, raphael-rag, llama-server |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | llama-server |
| `worker-01` | diskless-alpine-worker | *(none)* |

`worker-01` is the only node in the cluster with zero running services. It functions as a **reserve capacity slot** — available for workloads but not yet committed to any role beyond being a reachable, drift-free compute resource.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. The machine requests a boot image via DHCP/TFTP. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry-standard protocol for storing and retrieving data via HTTP REST calls. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (like YAML) rather than manual processes. |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what is actually observed on the machine (`detected`). Zero drift means the system matches its specification. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including both the hostname and the domain (e.g., `worker-01.lab.local`). |
| **RAM disk** | A portion of RAM treated as a block device. Diskless nodes run entirely from RAM, meaning all state is lost on reboot. |
| **SeaweedFS** | An open-source distributed file system designed for storing

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:44 PM EST.*
