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
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved at boot time from the inventory file rather than being hardcoded. The `profile_infra.yaml` schema (version `1.0`) pulls these values from `~/homelab-iac/inventory.json`, keeping the profile portable across hardware revisions.

### Endpoint

| Field | Template |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is registered (`registered: true`), meaning discovery and telemetry pipelines will include it in topology scans and the `build_topology_json()` output.

### Services

No services are currently defined, detected, or planned at the service level. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This contrasts with peer nodes like `agx-orin` (running qdrant, raphael-rag, and llama-server) or `maynard-Z170N-Gaming-5` (running llama-server with qwen2.5-coder-7b).

### Role Roadmap

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this would add a SeaweedFS volume server process, contributing distributed object storage capacity to the cluster.

---

## Deployment & Wiring

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) processes worker-01 through `_merged_meta()`. Since no explicit service metadata exists, the function's default fallback applies:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

The `build_topology_json()` function reads `inventory.json`, iterates all registered nodes, and merges telemetry. Worker-01 will appear in the topology with zero expected services and a `WORKER` badge.

### Drift Detection

The `state_semantics` block defines three layers:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

Worker-01 shows `drift: none`, meaning the discovery pipeline has confirmed that the node's live state matches its defined state exactly. No systemd units, no unexpected processes, no configuration divergence.

### Network Boot & Diskless Operation

As a diskless Alpine node, worker-01 relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The root filesystem is mounted as a tmpfs overlay. Any persistent state must be handled externally — via network mounts, distributed storage (the planned SeaweedFS integration), or ephemeral scratch space that resets on reboot.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` future role is activated, the node will run a SeaweedFS volume server process. This would require:

1. A systemd unit (or equivalent init service) for the volume server
2. Network connectivity to the SeaweedFS master servers
3. Sufficient RAM to serve as a volume store
4. Updates to `services.defined` in `profile_infra.yaml` with the new unit name and port

The bringup would follow the Service Bringup Standard Operating Procedure (`homelab-iac/docs/runbooks/service-bringup-sop.md`), ensuring the new service is registered in the profile, monitored by telemetry, and validated against drift detection.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **iPXE** | An open-source network boot firmware implementing PXE and more. |
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object stores. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.lab.local`). |
| **Drift** | The difference between defined (intended) state and detected (actual) state on a node. |
| **SeaweedFS** | An open-source distributed object storage system designed for billions of files, offering S3-compatible APIs. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using the first letters of each word (e.g., PXE, FQDN). |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and busybox, commonly used in containers and diskless setups. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:33 AM EST.*
