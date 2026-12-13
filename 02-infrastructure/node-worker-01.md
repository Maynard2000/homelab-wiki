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

Because the node is diskless, the OS field is expected to reference a minimal Alpine Linux image loaded into RAM via network boot. The init system is likewise templated — typical diskless Alpine setups use OpenRC or a minimal initramfs-based boot chain.

### Endpoint & Network Identity

The node's network identity is fully templated:

| Field | Template Variable |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

These resolve at render time from `inventory.json`, so the actual address, port, and hostname are managed centrally. This is consistent with the homelab's pattern: every node's endpoint data lives in the inventory file, and `profile_infra.yaml` references it via variable substitution.

### Services

The services arrays are all empty:

- **defined:** `[]` — no operator-authored service intent.
- **detected:** `[]` — no services observed running.
- **future:** `[]` — no planned services yet (though the `seaweedfs-volume` role hints at future storage workloads).

This contrasts with nodes like `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server`). `worker-01` is intentionally blank — a clean slate.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and merges it with live telemetry. For `worker-01`, the default metadata payload assigns `role_badge: "WORKER"` and `purpose: "Cluster node."` with an empty `expected_services` list. The telemetry collector reads `inventory.json`, builds a topology JSON, and compares defined vs. detected states to compute drift. Since `worker-01` has no services, its drift calculation is trivially `none`.

## Deployment & Wiring

### Network Boot & Registration

As a diskless node, `worker-01` does not boot from local media. Its deployment lifecycle is:

1. **PXE/network boot** — the node fetches its Alpine Linux image over the network at power-on.
2. **Registration** — the node appears in `inventory.json` with its IP, SSH port, and FQDN.
3. **Profile inclusion** — `profile_infra.yaml` references the node under `nodes.worker-01` with `registered: true`.

No systemd units, Ansible playbooks, or service bringup steps are currently defined for this node. When services are eventually assigned (e.g., the planned `seaweedfs-volume` role), they will follow the homelab's standard service bringup SOP documented in `homelab-iac/docs/runbooks/service-bringup-sop.md`.

### Ports

No ports are currently defined or detected. When services are added, they will be declared in the `services.defined` block with explicit `port` and `unit` fields, following the pattern used by other nodes (e.g., `qdrant` on port `6333`, `llama-server` on port `8080`).

### Drift Monitoring

The `status.drift: none` field confirms that the operator's defined intent matches the machine's detected reality. The telemetry pipeline continuously checks this alignment. For a diskless node with no services, drift will remain `none` unless the node fails to boot or its role badge changes unexpectedly.

### Future: SeaweedFS Volume

The `future` role of `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. When activated, this role would require:

- A SeaweedFS volume server unit (systemd or equivalent).
- Port declarations for the volume server and possibly a Filer component.
- Network storage configuration to persist data off-node (since the node itself is diskless).

This would transform `worker-01` from a blank compute resource into a distributed storage node, complementing the cluster's existing compute and inference workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of local storage. Used here for diskless boot. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.homelab.local`) that uniquely identifies a node on the network. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The homelab maintains SOPs for tasks like service bringup. |
| **Drift** | The difference between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed object storage system that provides an S3-compatible API. The `seaweedfs-volume` future role would add this capability to the cluster. |
| **S3** | Simple Storage Service — Amazon's object storage API, which has become a de facto standard for S3-compatible storage systems. |
| **RAM disk** | A portion of RAM treated as block storage. Diskless nodes run entirely from RAM, making all data ephemeral (lost on reboot). |
| **Init system** | The first process started at boot (PID 1) that manages system services. Common options include systemd, OpenRC, and busybox init. |
| **Telemetry** | Automated collection of metrics and state data from nodes. The homelab uses `telemetry_payload.py` to gather node status and compute drift. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. The homelab uses `profile

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:21 AM EST.*
