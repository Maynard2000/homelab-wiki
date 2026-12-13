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

Because the node is diskless, the OS field resolves to an Alpine Linux netboot image. The init system is whatever the Alpine base image ships with (typically OpenRC). Docker availability is templated, suggesting container support is optional and may be toggled per deployment.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three endpoint values are inventory-templated. The actual IP, port, and fully-qualified domain name are resolved from `inventory.json` at render time, keeping this profile environment-agnostic.

### Services

The services block is intentionally empty across all three states:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no planned services yet (though the `seaweedfs-volume` role hints at future work).

This is consistent with a bare worker node: it provides raw compute, not application services.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script picks up `worker-01` through the standard topology builder. Its `build_topology_json()` function reads `inventory.json`, iterates all registered nodes, and merges metadata from `_merged_meta()`. For `worker-01`, the default metadata applies:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (no services to track)

The telemetry collector will report the node's status (active/detected) and drift state but will find no service-level metrics to gather, since no units are defined or detected.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM on each startup. The provisioning chain works as follows:

1. **DHCP/PXE** assigns an IP and points the node to a boot server.
2. **Alpine netboot image** loads into RAM — no local disk writes.
3. **SSH access** becomes available on `${INVENTORY.worker-01.ssh_port}` once the OS is up.

No systemd units, playbooks, or persistent service configurations are currently wired to this node. There are no Ansible playbooks, systemd files, or port mappings defined in `profile_infra.yaml` for `worker-01`.

### Future: SeaweedFS Volume

The `future` role `seaweedfs-volume` signals a planned deployment of [SeaweedFS](https://github.com/seaweedfs/seaweedfs) — a distributed, S3-compatible object store. When activated, this would involve:

- Defining a `seaweedfs` service entry with a volume server port and systemd unit.
- Moving the node from `services.defined: []` to a populated service list.
- Updating drift detection to monitor the new unit.

No ports, units, or playbooks exist for this yet — it remains purely aspirational in the profile.

### Drift Monitoring

The homelab's drift detection compares `defined` vs. `detected` states. For `worker-01`, both report `active` with `drift: none`. Since no services are defined, drift detection is limited to node-level status (is the node reachable and running?). The telemetry pipeline will flag the node as drifted only if it goes offline or its role badge changes unexpectedly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. "S3-compatible" means a system speaks the same API, so tools written for AWS S3 work against it. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a machine (e.g., `worker-01.homelab.local`), as opposed to a short hostname. |
| **Drift** | The gap between what the operator *intends* (`defined`) and what the machine *actually does* (`detected`). Zero drift means perfect alignment. |
| **SeaweedFS** | An open-source distributed file system and object store that provides an S3-compatible API. It's designed for high performance with many small files. |
| **Netboot** | Booting a machine entirely over the network — no local OS install. The entire operating system lives in RAM and is re-downloaded on every boot. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (and others) as an alternative to systemd. Manages system services and boot processes. |
| **IaC** | Infrastructure as Code — the practice of defining and managing infrastructure (servers, networks, services) through machine-readable config files rather than manual setup. |
| **RAM disk** | A portion of RAM treated as if it were a disk drive. Data is lost on reboot, making it ideal for stateless, ephemeral workloads. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:21 PM EST.*
