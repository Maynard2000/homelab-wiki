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

Hardware specs are templated through the inventory variable system (`${INVENTORY.worker-01.*}`), meaning the actual model, RAM, OS, init system, and Docker availability are resolved at render time from `inventory.json`. This keeps `profile_infra.yaml` portable across heterogeneous hardware.

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field resolves to an Alpine Linux netboot image. The init system is expected to be [OpenRC](/glossary#openrc) (Alpine's default), not [systemd](/glossary#systemd).

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All endpoint details are inventory-driven. The node is marked `registered: true`, confirming it appears in the authoritative `inventory.json` and is discoverable by the telemetry and drift-detection pipelines.

### Services

| Category | Count | Details |
|---|---|---|
| Defined | 0 | No services declared |
| Detected | 0 | None observed |
| Future | 0 | Planned via role only |

The empty service lists mean worker-01 is not currently running any named units. The telemetry pipeline's `build_topology_json()` function will still include it in the topology graph, but with an empty `expected_services` array.

### Role Roadmap

| Phase | Role | Purpose |
|---|---|---|
| Current | diskless-alpine-worker | Stateless compute |
| Future | seaweedfs-volume | Distributed object storage |

The `seaweedfs-volume` future role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml` ("Planned work; excluded from drift calculations"). When activated, this role would add SeaweedFS volume server services to the node, turning it into a distributed S3-compatible storage tier for the cluster.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, worker-01 relies on network boot infrastructure. The provisioning chain works as follows:

1. **[PXE](/glossary#pxe) boot** — The node's [NIC](/glossary#nic) requests an address and boot image via DHCP/TFTP.
2. **Alpine netboot** — A minimal Alpine Linux image loads into RAM ([tmpfs](/glossary#tmpfs)).
3. **Configuration injection** — Inventory variables and any boot-time scripts configure networking, [SSH](/glossary#ssh) keys, and service registration.
4. **Telemetry registration** — The node reports its status to the discovery pipeline, which populates `detected` fields in `profile_infra.yaml`.

### Ports & Connectivity

No service ports are currently defined or detected. The only expected open port is the SSH port (`${INVENTORY.worker-01.ssh_port}`) for remote management. When the `seaweedfs-volume` role is activated, additional ports for SeaweedFS volume serving and S3 API access will need to be opened and declared in the `services.defined` block.

### Systemd / Init

Since worker-01 runs Alpine Linux, it uses **OpenRC** rather than systemd. Any future service units (e.g., `seaweedfs.service`) would be managed via OpenRC init scripts or an Alpine-compatible service manager. This differs from the cluster's other nodes (`agx-orin`, `maynard-Z170N-Gaming-5`) which use systemd-managed `.service` units.

### Ansible & Playbooks

Worker-01 is registered in `profile_infra.yaml` and referenced via inventory variables. Any Ansible playbooks targeting this node would need to account for:

- **No persistent disk** — avoid tasks that write to local storage paths.
- **Alpine/OpenRC compatibility** — use `community.general.openrc_init` or equivalent modules instead of `systemd` module.
- **Ephemeral state** — all configuration must be idempotent and re-applied on every boot.

### Drift Monitoring

The telemetry pipeline compares `defined` vs. `detected` states. Currently both show `active` with `drift: none`. The `loaded_models` array is empty, confirming no inference workloads are running. Any future role activation (seaweedfs-volume) would introduce new detected services that must match the defined intent to maintain zero-drift status.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. Used here for diskless provisioning. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a de facto standard. SeaweedFS provides an S3-compatible layer. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`). |
| **Drift** | The difference between operator-defined intent (`defined`) and machine-observed reality (`detected`). Zero drift means perfect alignment. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to systemd. |
| **tmpfs** | A temporary filesystem that resides in RAM. Diskless nodes run their root filesystem here. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage, HDFS-like file systems, and volume management. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used during PXE boot to deliver boot images. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network, typically the first step in PXE boot. |
| **Telemetry** | Automated collection and reporting of node status, services, and health metrics to a central pipeline

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:15 PM EST.*
