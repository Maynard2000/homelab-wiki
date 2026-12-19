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
| Status (detected) | unreachable |
| Drift | present |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | *(none)* |

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime.

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly in the node definition.

| Spec | Source Template |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been onboarded into active management — it exists in the inventory as a planned or provisional entry but is not currently under automated provisioning or discovery.

### Services

No services are defined, detected, or planned in the current profile. The `services` block is empty across all three states (`defined`, `detected`, `future`). This is consistent with a diskless worker that boots into a minimal environment and receives workloads on demand rather than running persistent daemons.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose of `"Cluster node."` to any node without explicit metadata. Since `worker-01` is unreachable, no live telemetry is collected. The `build_topology_json()` function reads `inventory.json` and merges metadata, but without a reachable endpoint, `worker-01` will appear in topology output with no observed state.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs. The root filesystem is mounted as a RAM disk (tmpfs or similar), and any persistent state must be handled externally — either via network-attached storage or by writing to a remote service.

Key deployment considerations:

- **PXE/DHCP** — the node's MAC address must be registered in the DHCP/PXE server configuration to receive a boot image.
- **Init system** — templated via `${INVENTORY.worker-01.init}`; likely OpenRC (Alpine default) rather than systemd.
- **No systemd units** — since no services are defined, there are no `.service` files to manage. If services are added in the future, they would follow the cluster convention of `name.service` units with declared ports.

### Planned Role: seaweedfs-volume

The `future` role `seaweedfs-volume` suggests this node will eventually run a SeaweedFS volume server, providing distributed object storage. When activated, this would require:

- A defined service entry with a unit name and port (SeaweedFS volume servers typically listen on port `8080` for volume operations).
- Network-attached or replicated storage for volume data, since the node has no local disk.
- Integration with the cluster's S3-compatible API layer.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) indicates the node is either powered off, misconfigured on the network, or not yet physically deployed. To resolve:

1. Verify the node is powered on and connected to the correct network segment.
2. Confirm DHCP/PXE registration matches the node's MAC address.
3. Ensure the IP in `inventory.json` matches the address the node actually receives.
4. Re-run discovery to update the `detected` state.

Once reachable, the telemetry pipeline will pick up the node and populate detected roles and services, bringing `defined` and `detected` into alignment.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network automatically. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) identifying a specific host. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **tmpfs** | Temporary file storage in RAM — provides fast, volatile filesystem space that clears on reboot. |
| **Drift** | A mismatch between the operator-defined desired state and the machine-observed actual state. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage with horizontal scalability. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **RAM disk** | A block device residing in RAM, used as a filesystem — essential for diskless boot scenarios. |
| **Telemetry** | Automated collection of runtime data (status, services, roles) from nodes for monitoring and drift detection. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:09 AM EST.*
