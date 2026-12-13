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

Because the node is diskless, the OS field will reference a minimal Alpine image loaded into RAM. The init system is likely OpenRC (Alpine default) rather than systemd, which affects how services are managed once workloads are assigned.

### Network Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All endpoint values are resolved from `inventory.json` at render time, following the same templating pattern used by every other node in the cluster.

### Services

The services block is intentionally empty across all three states:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no planned services yet (the `seaweedfs-volume` role is listed under roles, not services).

This is by design. `worker-01` acts as a raw compute pool. When a role is promoted from `future` to `defined`, corresponding service entries (name, port, unit, state) will be added to the YAML, and the telemetry pipeline (`lab-runner/telemetry_payload.py`) will begin tracking them.

### Telemetry Integration

The telemetry collector in `lab-runner/telemetry_payload.py` assigns a default role badge of `WORKER` and purpose of `"Cluster node."` for any node without explicit metadata. It then merges any services listed under `services.defined` into the `expected_services` list. Since `worker-01` has no defined services, its telemetry entry will carry an empty expected-services array — a clean baseline that makes future drift detection straightforward.

## Deployment & Wiring

### Provisioning Flow

As a diskless node, `worker-01` follows a network-boot provisioning path:

1. **PXE boot** — the node's firmware requests an address and boot image via DHCP/TFTP.
2. **RAM disk load** — a minimal Alpine Linux image is fetched and loaded entirely into memory.
3. **Registration** — the node registers itself in the cluster inventory (`inventory.json`), making its endpoint and hardware specs available to `profile_infra.yaml`.
4. **Workload assignment** — once registered, the orchestrator (Ansible playbooks in `~/homelab-iac/`) can push roles and services.

### Ports & Firewall

No ports are currently open or expected. When services are added (e.g., a SeaweedFS volume server), the standard pattern from `profile_infra.yaml` applies:

```yaml
services:
  defined:
  - name: seaweedfs-volume
    port: '<port>'
    unit: seaweedfs-volume.service
    state: enabled
```

The telemetry collector will then verify the port is listening and the unit is running.

### Systemd / Init

Because the node runs Alpine Linux, service management will use **OpenRC** (`rc-service`, `rc-update`) rather than systemd. The `init` field in the inventory (`${INVENTORY.worker-01.init}`) should reflect this. Any Ansible playbooks targeting this node must account for the init system difference compared to systemd-based nodes like `agx-orin` or `maynard-Z170N-Gaming-5`.

### Drift Monitoring

The `state_semantics` block in `profile_infra.yaml` defines the drift model:

- **Defined** = operator-authored intent (authoritative).
- **Detected** = machine-observed reality (read-only, refreshed by discovery).
- **Future** = planned work (excluded from drift calculations).

Currently, `drift: none` confirms the node matches its declared state exactly. Any future service additions will be tracked through this same mechanism.

### Playbook Considerations

When `worker-01` receives its first workload, the Ansible playbook should:

1. Verify network boot integrity (RAM disk checksum).
2. Install and configure the target service using OpenRC commands.
3. Register the service in `profile_infra.yaml` under `services.defined`.
4. Confirm telemetry pickup via `telemetry_payload.py`.

The node's stateless nature means playbooks should be idempotent and assume no prior state — every run starts from a clean slate.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network during startup. |
| **RAM disk** | A block of volatile memory (RAM) emulated as a disk drive. Data is lost on reboot, which is exactly what makes `worker-01` stateless. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distros. It manages services via `rc-service` and `rc-update` commands, as an alternative to systemd. |
| **Drift** | The difference between what the operator *declared* a node should look like (defined) and what the node *actually* looks like (detected). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed object storage system that provides an S3-compatible API. The `seaweedfs-volume` future role would turn `worker-01` into a storage node. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. "S3-compatible" means any system that speaks the same API. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable config files (like `profile_infra.yaml`) rather than manual processes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including both the hostname and the domain (e.g., `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:21 PM EST.*
