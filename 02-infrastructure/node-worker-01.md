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

Because the node is diskless, the OS field is expected to reference a minimal Alpine variant. The init system and Docker availability are declared but not yet exercised — no containers or systemd units are defined.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All endpoint values are inventory-templated. The actual IP, port, and FQDN are resolved from `inventory.json` at render time, keeping the profile portable.

### Services

| Category | Count | Details |
|---|---|---|
| Defined | 0 | No services declared |
| Detected | 0 | None observed |
| Future | 0 | Planned via role only |

The node is intentionally service-free. The telemetry collector (`lab-runner/telemetry_payload.py`) will still enumerate it in `topology.json` with `role_badge: "WORKER"` and an empty `expected_services` list, ensuring it appears in cluster dashboards without false-positive service alerts.

### Role Roadmap

| Phase | Role | Purpose |
|---|---|---|
| Current | diskless-alpine-worker | Bare compute, stateless |
| Future | seaweedfs-volume | Distributed S3 storage |

The `seaweedfs-volume` future role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. When activated, it will require new service definitions (SeaweedFS volume server unit, port, and state) added to the `services.defined` block.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM on each startup. The provisioning flow:

1. **PXE boot** — the node's NIC requests an address and boot image via DHCP/TFTP.
2. **RAM disk load** — Alpine's `modloop` loads into memory; no local disk is written.
3. **Init** — the init system (declared in inventory) starts the base environment.
4. **Registration** — the node reports its status to the cluster's discovery layer, which populates `services.detected` and `status.detected` in the next `profile_infra.yaml` refresh cycle.

### Ports & Firewall

No ports are currently defined or detected. When the `seaweedfs-volume` role is activated, the following will need to be wired:

| Service | Port | Unit | State |
|---|---|---|---|
| seaweedfs-volume | TBD | TBD | TBD |

Until then, no firewall rules, port forwards, or reverse-proxy entries are needed for this node.

### Systemd & Playbooks

No systemd units are defined for `worker-01`. The node's minimalism means there are no `.service` files to manage, no timers, and no socket-activation configs. Ansible playbooks targeting this node (if any exist) would focus on:

- PXE boot configuration (DHCP reservations, TFTP image paths)
- Inventory registration in `inventory.json`
- Telemetry inclusion in `lab-runner` topology collection

### Drift Monitoring

The `status.drift: none` field confirms that the operator's defined intent matches the machine-observed reality. The telemetry pipeline (`telemetry_payload.py`) compares `services.defined` against `services.detected` on each collection cycle. For `worker-01`, both lists are empty, so no drift is flagged. If a service were to appear on the node without being declared in the profile, drift would be reported as a mismatch.

### Integration with Cluster Topology

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json`, merges metadata from `_merged_meta()`, and produces a topology map. `worker-01` appears in this map with:

- **Role badge:** `WORKER` (default fallback)
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty)

This ensures the node is visible in any topology-aware dashboard or automation that consumes `topology.json`, even though it carries no active workloads today.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local drive. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **TFTP** | Trivial File Transfer Protocol — a lightweight protocol used during PXE boot to transfer small files like boot images. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network automatically. |
| **RAM disk** | A portion of RAM treated as a block device; used here as the entire root filesystem for the diskless node. |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what the machine is actually running (`detected`). |
| **Modloop** | An Alpine Linux mechanism that loads kernel modules into a RAM-based loop device at boot time. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage, HDFS-like file storage, and a Filer layer. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.homelab.local`). |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word in a term (e.g., PXE, S3, DHCP).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:15 AM EST.*
