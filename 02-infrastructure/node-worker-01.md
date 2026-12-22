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

Hardware specs are templated through the inventory variable system (`${INVENTORY.worker-01.*}`), meaning the actual model, RAM, OS, init system, and Docker availability are resolved at render time from `~/homelab-iac/inventory.json`. This keeps `profile_infra.yaml` portable across hardware revisions.

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

| Field | Source Variable |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When `seaweedfs-volume` is activated, the node will host SeaweedFS volume server processes, contributing distributed object storage capacity to the cluster.

### Services

Currently empty across all three states:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

No [systemd](/glossary#systemd) units, containers, or listeners are declared or observed. The node is a clean slate.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless Alpine node, `worker-01` relies on network boot infrastructure (PXE/DHCP/TFTP or iPXE) to load its kernel and initramfs. The init system and OS details are captured in inventory variables, allowing the provisioning pipeline to adapt to different boot methods.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node state and merges it with metadata. For `worker-01`, the default metadata path applies:

```python
default(host, {
    "role_badge": "WORKER",
    "purpose": "Cluster node.",
    "expected_services": []
})
```

Since no services are defined, the `expected_services` list remains empty. The topology builder (`build_topology_json`) reads from `inventory.json` and includes `worker-01` in the cluster map alongside `agx-orin`, `maynard-Z170N-Gaming-5`, and `orin-nano`.

### Drift Detection

The cluster uses a **defined vs. detected** model:

- **Defined** — operator-authored intent in `profile_infra.yaml` (authoritative).
- **Detected** — machine-observed reality, refreshed by discovery.
- **[Drift](/glossary#drift)** — computed as the delta between defined and detected.

For `worker-01`, drift is `none`. Both states report `active`, and the role badge matches exactly. This means discovery is successfully reaching the node and confirming its runtime configuration.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

1. A systemd unit for `seaweedfs` volume server (e.g., `seaweedfs-volume.service`).
2. Port declarations added to the `services.defined` block in `profile_infra.yaml`.
3. Network storage mounts or replication targets configured for the volume server to persist data chunks.

The service bringup should follow the cluster's **Service Bringup Standard Operating Procedure** (`homelab-iac/docs/runbooks/service-bringup-sop.md`), which governs how new services are declared, deployed, and verified.

### Cluster Context

`worker-01` sits alongside these nodes in the homelab:

| Node | Role | Key Services |
|---|---|---|
| `agx-orin` | tier-2-deep-strategist | qdrant, raphael-rag, llama-server |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | llama-server |
| `orin-nano` | *(registered)* | *(see inventory)* |
| `worker-01` | diskless-alpine-worker | *(none yet)* |

The cluster's inference workloads currently run on `agx-orin` (Qwen4-35B-A3B) and `maynard-Z170N-Gaming-5` (qwen2.5-coder-7b). `worker-01` is positioned to offload storage or compute as the cluster scales.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image via DHCP and TFTP. |
| **iPXE** | An open-source network boot firmware that extends PXE with more flexibility (HTTP boot, iSCSI, etc.). |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network automatically. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol often used during network boot to deliver kernel/initramfs files. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object storage. SeaweedFS provides an S3-compatible interface. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large amounts of small files. It provides S3-compatible object storage and is designed for horizontal scaling. |
| **Drift** | In this cluster's context, the difference between what the operator *intends* (defined) and what the machine *actually reports* (detected). Zero drift means perfect alignment. |
| **Init system** | The first process that runs when an OS boots (PID 1). Common examples: systemd

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:39 AM EST.*
