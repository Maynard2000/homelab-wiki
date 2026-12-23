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

Hardware specs are templated through the inventory layer, keeping the profile portable across physical replacements:

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

All values resolve at render time from `~/homelab-iac/inventory.json`. This means the YAML profile stays stable even if the underlying hardware is swapped — a natural fit for a diskless node that may be re-provisioned frequently.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The endpoint block follows the same templating pattern used across all cluster nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`), ensuring uniform discovery and SSH access.

### Services

```yaml
services:
  defined: []
  detected: []
  future: []
```

No services are currently defined, detected, or planned at the service level. The telemetry pipeline's service-collection logic iterates over `services.defined`, extracting `unit` and `name` fields to build the `expected_services` list — for worker-01, this list is empty. The node contributes zero service entries to the topology JSON.

### Role Roadmap

| Phase | Role |
|---|---|
| Current (defined & detected) | diskless-alpine-worker |
| Future (planned) | seaweedfs-volume |

The `seaweedfs-volume` future role signals intent to run a [SeaweedFS](https://github.com/seaweedfs/seaweedfs) volume server, adding distributed, S3-compatible object storage to the cluster. This role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml` — only `defined` and `detected` are compared.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless Alpine node, worker-01 relies on network boot infrastructure (PXE/DHCP/TFTP or similar) to load its kernel and [initramfs](/glossary#initramfs). The OS runs entirely in [RAM](/glossary#ram). No persistent root filesystem is assumed.

### Telemetry Integration

The node is registered (`registered: true`) and appears in the inventory JSON. The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects its status during discovery runs. Because no services are defined, the node's telemetry footprint is limited to:

- **Reachability** — confirmed by discovery (status: `detected: active`)
- **Role match** — `diskless-alpine-worker` confirmed in both defined and detected states
- **Service count** — zero, contributing no ports or units to the cluster service map

### Drift Monitoring

The `state_semantics` block in `profile_infra.yaml` defines the drift model:

- **Defined** = operator-authored intent (authoritative)
- **Detected** = machine-observed reality (read-only, refreshed by discovery)
- **Future** = planned work (excluded from drift calculations)

For worker-01, `drift: none` confirms that the node's observed state matches the declared intent exactly. Any future service additions (e.g., SeaweedFS) would need to be added to `services.defined` first, then deployed, and would only show `drift: none` once detected.

### Comparison with Cluster Peers

| Node | Role | Services |
|---|---|---|
| `agx-orin` | edge-ai-worker | qdrant, raphael-rag, llama-server |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | llama-server |
| `worker-01` | diskless-alpine-worker | *(none)* |

Worker-01 is the only node with an empty service list, making it a pure compute resource rather than a service host.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network instead of a local disk. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage with horizontal scalability. |
| **Drift** | The difference between what is *declared* (defined) and what is *observed* (detected) on a node. Zero drift means perfect alignment. |
| **Defined** | Operator-authored intent in the IaC profile — the authoritative source of truth for a node's expected state. |
| **Detected** | Machine-observed reality, refreshed automatically by discovery runs. Read-only. |
| **Future** | Planned roles or services excluded from drift calculations — a roadmap marker, not a current requirement. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **Telemetry** | Automated collection of node status, service health, and role data for monitoring and topology mapping. |
| **Init** | The init system managing a node's boot process and service lifecycle (e.g., systemd, OpenRC). |
| **Diskless** | A node that boots and runs entirely from network-loaded images and RAM, with no persistent local storage. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:50 PM EST.*
