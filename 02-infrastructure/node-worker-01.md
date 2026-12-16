# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data-migration concerns.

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

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly in the manifest.

| Spec | Source Template |
|---|---|
| Model / Hardware | `${INVENTORY.worker-01.hardware}` |
| Memory (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` drives drift reporting.

### Services

No services are defined, detected, or planned in the current manifest. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This contrasts with nodes like `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server` on port 8080).

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's active discovery and management loop. Registration would typically involve:

1. Adding the node's SSH key to the cluster's authorized-keys set.
2. Ensuring the node's IP and SSH port are resolvable from the control plane.
3. Confirming the node appears in `inventory.json` with valid endpoint data.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and merges it with live telemetry. For `worker-01`, the default metadata payload assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

The telemetry collector iterates over `services.defined` entries, extracting unit names or service names to build the expected-services list. Since `worker-01` has no defined services, the expected list remains empty.

### Drift Resolution

Drift is currently **present** because the node is defined as `active` but detected as `unreachable`. To resolve:

1. **Verify network connectivity** — confirm the node is powered on and reachable at its templated IP address.
2. **Check PXE/boot infrastructure** — as a diskless node, it depends on network boot. Ensure the PXE server, DHCP, and TFTP services are operational.
3. **Re-run discovery** — once reachable, the discovery process should detect the `diskless-alpine-worker` role and update `detected` status to `active`, clearing drift.

### Planned Expansion: SeaweedFS

The `future` role `seaweedfs-volume` suggests the node will eventually host SeaweedFS volume server instances. When activated, this would require:

- Defining a `seaweedfs-filer` or `seaweedfs-volume` service entry in `profile_infra.yaml` with appropriate port, unit name, and state.
- Ensuring sufficient RAM for SeaweedFS's in-memory metadata structures (critical for diskless operation).
- Configuring replication with other cluster nodes to avoid data loss on reboot.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network rather than a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.homelab.local`) that uniquely identifies a node on the network. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a de facto standard for S3-compatible storage systems like SeaweedFS. |
| **Drift** | The discrepancy between `defined` (operator intent) and `detected` (machine reality) states. Drift signals that a node is not matching its expected configuration. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol used by PXE to download boot files to diskless clients. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system providing S3-compatible object storage and a POSIX-like file system. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **RAM** | Random Access Memory — volatile memory; in diskless setups, the entire OS and workloads run from RAM. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote terminal access to a machine. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from the initial letters of a phrase (e.g., PXE, SSH, IaC). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:34 AM EST.*
