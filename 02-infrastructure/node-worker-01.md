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

Because the node is diskless, the OS field resolves to an Alpine Linux netboot image. The init system and Docker availability are inventory-driven, allowing the same profile to describe physical or virtual worker nodes interchangeably.

### Endpoint & Networking

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three endpoint values are templated. The node is registered (`registered: true`) and reachable via SSH on the configured port.

### Services

The services block is intentionally empty across all three states:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no planned services yet (the `seaweedfs-volume` role is listed under roles, not services).

This is by design. `worker-01` is a raw compute slot, not a service host. When workloads are assigned, they will appear here first as `defined` entries with `name`, `port`, `unit`, and `state` fields, following the same schema used on `agx-orin` and `maynard-Z170N-Gaming-5`.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects node metadata and telemetry for the cluster dashboard. For `worker-01`, the default metadata payload assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty, matching the profile)

The telemetry collector iterates over `services.defined` entries, extracts unit names, and appends them to the expected-services list. Since `worker-01` has no defined services, the list remains empty. The topology JSON builder reads `inventory.json` and merges this metadata with live telemetry (if `live=True`) to produce the cluster-wide topology view.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot infrastructure (PXE/DHCP/TFTP or equivalent) to load its Alpine Linux kernel and initramfs into RAM. The specific boot server and configuration are managed outside `profile_infra.yaml` — the profile only describes the node's *intended state*, not its boot mechanism.

### Systemd & Service Management

With no services defined, there are no systemd units to manage on this node. When the `seaweedfs-volume` role is activated, a corresponding systemd unit (e.g., `seaweedfs-volume.service`) will be added to the `services.defined` block with its port and state, and a unit file will be deployed to the node.

### Ansible Playbooks & IaC

The node is described in `~/homelab-iac/profile_infra.yaml` under the `nodes.worker-01` key. Configuration management follows the homelab's standard pattern:

1. **Inventory resolution** — `inventory.json` provides concrete values for all `${INVENTORY.worker-01.*}` templates.
2. **Profile rendering** — `profile_infra.yaml` is processed to produce a fully-resolved node description.
3. **Drift detection** — the telemetry system compares `defined` vs. `detected` states. Currently, drift is `none`.

No Ansible playbooks or port mappings are currently associated with `worker-01` because the node hosts no services. Ports, firewall rules, and systemd wiring will be added when workloads are assigned.

### Drift Monitoring

The cluster's drift detection compares operator-defined intent against machine-observed reality. For `worker-01`:

- **Defined status:** `active`
- **Detected status:** `active`
- **Drift:** `none`

This means the node is up, reachable, and its observed role matches the declared role. Any deviation (e.g., the node going offline, a role mismatch, or unexpected services appearing) would be flagged as drift.

### Future: SeaweedFS Volume Role

The `future` role of `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. When activated, this role will require:

- A SeaweedFS volume server binary or container
- A systemd unit file
- Network port configuration for volume access
- Integration with the cluster's S3-compatible API layer

Until then, `worker-01` remains a clean, empty compute slot — ready to be assigned work without any legacy state to clean up.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard. An "S3-compatible" service speaks the same API, allowing tools written for AWS S3 to work against local storage. |
| **IaC** | Infrastructure as Code — the practice of describing server configurations, networks, and services in version-controlled files (like YAML or JSON) rather than configuring machines by hand. |
| **Drift** | The difference between what you *intended* a system to look like (defined state) and what it *actually* looks like (detected state). Zero drift means intent and reality match. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a machine, including its hostname and domain suffix (e.g., `worker-01.lab.local`). |
| **RAM disk** | A portion of a computer's RAM treated as if it were a disk drive. Data stored there is fast but lost on reboot — ideal for diskless, stateless nodes. |
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:20 AM EST.*
