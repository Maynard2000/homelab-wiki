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
| Memory (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the `os` field will resolve to an Alpine Linux variant, and `init` will reflect whatever init system the netboot image ships with (typically OpenRC or BusyBox init). Docker availability depends on whether the netboot image includes a container runtime.

### Endpoint & Network Identity

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The endpoint block follows the standard homelab pattern: address, SSH port, and fully-qualified domain name are all resolved from `inventory.json` at render time. This means the node's IP, SSH configuration, and DNS identity are managed centrally and can be changed without editing the profile.

### Services

The services arrays are empty across all three states:

| State | Defined | Detected | Future |
|---|---|---|---|
| Services | `[]` | `[]` | `[]` |

No systemd units, no Docker containers, no listening ports. The node is a blank slate. When services are eventually assigned, they will follow the homelab convention seen on other nodes — a `name`, `port`, `unit`, and `state` entry in the `defined` block, with a corresponding `detected` entry confirming the service is actually running.

### Telemetry & Discovery

The `lab-runner/telemetry_payload.py` script collects telemetry from all registered nodes. For `worker-01`, the default metadata payload assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty, matching the profile)

The telemetry collector merges `expected_services` from the profile with any services detected at runtime. Since both are empty, the node reports zero services to the topology dashboard.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot infrastructure (PXE/DHCP/TFTP or similar) to load its Alpine Linux image into RAM on each power cycle. The specific boot mechanism is not detailed in `profile_infra.yaml` but is managed outside the IaC profile — likely at the DHCP/PXE server level.

### Registration in IaC

The node is registered (`registered: true`) in `profile_infra.yaml`, which means:

- The telemetry system will poll it for status and drift detection.
- The topology builder (`build_topology_json`) will include it in cluster maps.
- Any Ansible playbooks or automation targeting the cluster will be aware of its existence.

### Drift Monitoring

The `state_semantics` block in `profile_infra.yaml` defines three states:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

For `worker-01`, defined and detected are aligned (`drift: none`), and the future state is also `active`. The `seaweedfs-volume` role in the `future` block is excluded from drift calculations until it moves into `defined`.

### Planned Expansion: SeaweedFS

The `future` role `seaweedfs-volume` signals an upcoming transition. When activated, this would involve:

1. Adding a SeaweedFS volume server unit to the `defined` services block.
2. Specifying a port (SeaweedFS volume servers typically listen on `8080` by default).
3. Ensuring the diskless node has sufficient RAM for the volume cache.
4. Configuring replication or erasure coding across cluster nodes for durability.

Until then, `worker-01` remains a passive compute resource with no active workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol for booting a computer over the network without a local disk. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network automatically. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol often used alongside PXE to deliver boot images. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name specifying a node's exact location in the DNS hierarchy. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object storage. |
| **Drift** | The difference between the operator's defined intent and the actual detected state of a system. |
| **RAM disk** | A portion of RAM treated as a block device, used here as the root filesystem for diskless operation. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd. |
| **SeaweedFS** | An open-source distributed object storage system designed for horizontally scaling with billions of files. |
| **Telemetry** | Automated collection and transmission of node metrics and status data for monitoring. |
| **Topology** | The structural map of how nodes, services, and connections relate within the cluster. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:01 AM EST.*
