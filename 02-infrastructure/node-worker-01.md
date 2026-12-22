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

Hardware specs are declared via inventory variables, keeping the profile portable across physical units:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved at boot time from the inventory file (`~/homelab-iac/inventory.json`). The `profile_infra.yaml` schema references these variables rather than hardcoding values, so the same profile can describe any diskless Alpine node swapped into the cluster.

### Endpoint

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three are templated from the inventory, meaning the node's network identity is managed centrally. This is critical for a diskless node — its address must be resolvable before the OS even loads, typically via [DHCP](/glossary#dhcp) reservations or static ARP entries in the [PXE](/glossary#pxe) boot environment.

### Services

| Category | Count | Details |
|---|---|---|
| Defined | 0 | No services declared |
| Detected | 0 | Discovery confirms none running |
| Future | 0 | Planned services not yet specified |

The empty service lists are intentional. Unlike `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server`), worker-01 is a **blank slate**. The telemetry pipeline's `build_topology_json()` function will still include it in the cluster map, assigning it the default `WORKER` badge and an empty `expected_services` list.

### Role Roadmap

| Phase | Role | Purpose |
|---|---|---|
| Current | diskless-alpine-worker | Stateless compute |
| Future | seaweedfs-volume | Distributed object storage |

The `seaweedfs-volume` future role signals a planned integration with [SeaweedFS](https://github.com/seaweedfs/seaweedfs), a lightweight, S3-compatible distributed file system. When activated, worker-01 would host volume servers storing replicated chunks across the cluster. This would complement the existing compute nodes by adding a shared storage tier — currently absent from the cluster's architecture.

---

## Deployment & Wiring

### Network Boot & Registration

As a diskless node, worker-01's deployment pipeline differs from persistent-storage nodes:

1. **PXE boot** — The node's firmware requests an address and boot image via DHCP/TFTP. The init system (`${INVENTORY.worker-01.init}`) is loaded into a RAM disk.
2. **[Alpine Linux](/glossary#alpine-linux)** — The minimal OS runs entirely in memory. No root filesystem is written to local storage.
3. **Registration** — Once booted, the node is registered in `~/homelab-iac/inventory.json` with its IP, SSH port, and FQDN. The `profile_infra.yaml` entry references these values via `${INVENTORY.worker-01.*}` variables.
4. **Discovery** — The telemetry pipeline detects the node and confirms its role badge matches the defined `diskless-alpine-worker` designation. Drift is reported as `none`.

### Ports & Connectivity

No service ports are currently open on worker-01. The only active connection is **SSH** on `${INVENTORY.worker-01.ssh_port}`, used for remote management and discovery probes. When the `seaweedfs-volume` role is activated, additional ports will be required for SeaweedFS volume server communication (typically 8080 for the volume server HTTP API and 9333 for the master server), but these are not yet declared in the profile.

### Systemd & Init

The init system is declared as `${INVENTORY.worker-01.init}`. Since no services are defined, no systemd units are enabled or running. The node's minimal footprint means the init system's only job is to bring up networking and SSH — everything else is ephemeral.

### Playbooks & Automation

Worker-01 is managed through the same `homelab-iac` repository as other nodes. The `profile_infra.yaml` schema governs its declaration. When services are eventually added (e.g., SeaweedFS volume server), they will follow the standard pattern used by other nodes:

```yaml
services:
  defined:
  - name: seaweedfs-volume
    port: '<port>'
    unit: seaweedfs-volume.service
    state: enabled
```

The `lab-runner/telemetry_payload.py` script will automatically pick up any new service definitions, merge them into the `expected_services` list, and include them in the topology JSON output. No manual telemetry updates are needed.

### Drift Monitoring

The node's drift status is `none`, meaning the detected state perfectly matches the defined state. The telemetry pipeline compares `services.defined` against `services.detected` for each node. With both lists empty, there is nothing to drift. When services are added in the future, this comparison will begin actively monitoring whether the node's running state matches operator intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a computer to boot from the network instead of local storage. Used by diskless nodes like worker-01. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. SeaweedFS provides an S3-compatible layer. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access to a machine over a network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a node on the network. |
| **Drift** | The difference between *defined* state (what the operator wants) and *detected* state (what the

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:16 PM EST.*
