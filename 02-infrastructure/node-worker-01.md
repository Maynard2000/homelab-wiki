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
| Status (detected) | unreachable |
| Drift | present |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | *(none)* |

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime.

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs or hardware details into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the init system is likely a minimal initramfs-based boot (e.g., `busybox init` or `openrc`) rather than a full systemd installation. The Docker field is templated but currently unused — no containers are defined.

### Endpoint & Network Identity

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`) in the cluster inventory, which explains why discovery cannot reach it. Registration is the prerequisite for the telemetry collector (`lab-runner/telemetry_payload.py`) to include the node in topology scans. Until registered, the node will remain invisible to automated health checks and drift detection.

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none — unreachable)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Services

No services are defined, detected, or planned in the current manifest. The telemetry collector's `_merged_meta()` function would report an empty `expected_services` list for this node, falling back to the default role badge `WORKER` with purpose `"Cluster node."`

## Deployment & Wiring

### Bringing the Node Online

Since `worker-01` is currently unreachable and unregistered, the path to operational status involves several steps:

1. **Register in inventory** — Add the node's real IP, SSH port, and FQDN to `~/homelab-iac/inventory.json` under the `worker-01` key. Set `registered: true` in `profile_infra.yaml`.

2. **Network boot provisioning** — Ensure the PXE/DHCP infrastructure serves the correct Alpine diskless image to the node's MAC address. The initramfs must include network drivers and a mechanism to mount root over NFS or iSCSI (or run purely in RAM).

3. **SSH access** — Once booted, verify SSH connectivity on the templated port. The node needs at minimum a dropbear or OpenSSH server in its initramfs for remote management.

4. **Discovery integration** — After registration, the telemetry pipeline (`telemetry_payload.py`) will include `worker-01` in `build_topology_json()` output. Drift should resolve from `present` to `none` once the detected state matches the defined `active` status.

### Port & Service Map

Currently no ports are assigned. When the `seaweedfs-volume` role is activated, expect new service entries with dedicated ports for volume server and potentially filer/gateway endpoints. These would be added to the `services.defined` block with corresponding systemd (or OpenRC) unit names.

### Systemd / Init Considerations

As a diskless Alpine node, the init system is likely OpenRC rather than systemd. Service units would follow Alpine conventions (`/etc/init.d/` scripts) rather than `.service` files. If Docker is enabled (`${INVENTORY.worker-01.docker}`), containerized workloads could bypass init-system differences entirely.

### Playbook Integration

No Ansible playbooks currently target `worker-01`. Once the node is reachable, playbooks in `~/homelab-iac` should be extended to:

- Validate network boot configuration
- Apply SSH hardening
- Mount any remote storage volumes needed for the `seaweedfs-volume` future role
- Register the node with cluster discovery endpoints

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image via DHCP/TFTP before the OS loads. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `worker-01.lab.internal`), including both hostname and domain suffix. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing/retrieving objects. |
| **Drift** | The difference between what the operator *defined* (intent) and what the machine *actually* shows (reality). Drift means config has diverged or the node is unreachable. |
| **RAM disk** | A portion of RAM treated as block storage. Diskless nodes run entirely here — all data vanishes on reboot. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distros. An alternative to systemd, favored for minimal-footprint systems. |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files. Provides an S3-compatible API and horizontal scalability. |
| **Initramfs** | Initial RAM filesystem — a small filesystem loaded into memory during boot that provides just enough environment to mount the real root filesystem or, for diskless nodes, to serve as the entire OS. |
| **Telemetry** | Automated collection of metrics and state from machines. In this homelab, `telemetry_payload.py` gathers node status, services, and roles for dashboarding and drift detection. |
| **IaC** | Infrastructure as Code — managing servers and networks through declarative config files (like `profile_infra.yaml`) rather than manual setup, enabling reproducibility and version control. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:55 AM EST.*
