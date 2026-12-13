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

Because the node is diskless, the OS field likely references a minimal Alpine Linux netboot image. The init system and Docker availability are declared but not yet exercised — no services are defined or detected.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All endpoint values are inventory-templated, consistent with the homelab convention of keeping `profile_infra.yaml` environment-agnostic.

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage to the cluster.

### Services

The services block is empty across all three states:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

No systemd units, no ports, no running processes are declared. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will still collect and report on this node — it merges expected services from the inventory and flags any discrepancies — but with an empty list, the node contributes only uptime and reachability data.

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot (PXE/iPXE or equivalent) to load its Alpine Linux image into RAM on each startup. The specific boot infrastructure (DHCP scope, TFTP root, iPXE scripts) is managed outside `profile_infra.yaml` and lives in the network layer.

### Systemd & Ports

No systemd units are defined for this node. When services are eventually assigned (e.g., `seaweedfs-volume`), they will follow the homelab convention seen on other nodes:

- Each service gets a named `unit` (e.g., `seaweedfs.service`)
- A `port` is declared for discovery and firewall rules
- `state: enabled` ensures the unit starts on boot

### Ansible & Playbooks

The node is registered (`registered: true`) in the inventory, making it a target for Ansible playbooks. However, with no services defined, no service-specific playbooks or roles are currently applied. The node will be picked up by generic health-check and telemetry playbooks that iterate over all registered nodes.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script builds a topology JSON from `inventory.json` and merges metadata. For `worker-01`, the default metadata assigns:

- `role_badge`: `WORKER`
- `purpose`: `Cluster node.`
- `expected_services`: `[]`

The telemetry collector will report the node's reachability and status but has no service-level checks to perform.

### Drift Monitoring

The homelab's drift detection compares `defined` vs. `detected` states. For `worker-01`, both are `active` with `drift: none`. This means the node is reachable and its observed state matches the operator's intent. Any future service additions will be tracked: if a defined service fails to appear in `detected`, drift will be flagged.

### Planned Expansion: SeaweedFS

The `future` role `seaweedfs-volume` suggests the next deployment step. When activated, the operator would:

1. Add service definitions to the `worker-01` block in `profile_infra.yaml`
2. Create or reference an Ansible role for SeaweedFS volume server setup
3. Define the systemd unit and port
4. Update the `future` list to `defined` and re-render the profile

Until then, `worker-01` remains a clean, stateless compute resource — ready to accept workloads with zero legacy state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image via DHCP and TFTP. |
| **iPXE** | An open-source network boot firmware that extends PXE with scripting and HTTP boot support. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network automatically. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol often used during network boot to deliver initial boot files. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for compatible storage systems like SeaweedFS. |
| **SeaweedFS** | An open-source distributed object storage system designed for handling large amounts of small files with horizontal scalability. |
| **Drift** | The difference between what the operator has *defined* (intent) and what the machine is actually *detected* running (reality). Zero drift means perfect alignment. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation made of three letters (e.g., PXE, DHCP, S3). |
| **RAM** | Random Access Memory — volatile memory used for running processes; data is lost on power-off, which is why diskless nodes rely on it. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the hostname and domain suffix (e.g., `worker-01.homelab.local`). |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages how services start, stop

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:40 AM EST.*
