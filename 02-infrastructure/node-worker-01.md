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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — no hardcoded IPs, RAM sizes, or OS strings.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | diskless-alpine-worker |
| Detected (runtime) | *(none — unreachable)* |
| Future (planned) | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` mismatches trigger drift alerts.

### Services

No services are defined, detected, or planned for this node at present. The telemetry collector (`lab-runner/telemetry_payload.py`) will automatically populate `expected_services` from the `services.defined` list once entries are added. The default role badge for worker-class nodes in telemetry is `WORKER` with purpose `"Cluster node."`

---

## Deployment & Wiring

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been onboarded into the active Ansible inventory or discovered by the telemetry pipeline. To bring it online:

1. **Add to `inventory.json`** — populate the `worker-01` key with concrete values for `ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, and `docker`.
2. **Set `registered: true`** in `profile_infra.yaml` once the node is reachable.
3. **Verify discovery** — run the telemetry collector with `live=True` to confirm the node appears in `build_topology_json()` output with correct role and service data.

### Network Boot (PXE)

As a diskless node, `worker-01` requires:

- A **DHCP server** assigning an IP lease.
- A **PXE/TFTP server** serving the Alpine Linux netboot image.
- **RAM disk** sufficient for the OS and any ephemeral workload data.

No systemd units or Docker containers are currently wired. Once services are defined (e.g., a SeaweedFS volume server), they would be declared in `profile_infra.yaml` under `services.defined` with `name`, `port`, `unit`, and `state` fields, then deployed via the standard Ansible playbook flow from `~/homelab-iac`.

### Drift Resolution

Current drift (`defined: active` vs. `detected: unreachable`) indicates the node is either powered off, misconfigured on the network, or not yet PXE-booted. Resolution steps:

1. Confirm physical power and network connectivity.
2. Verify DHCP/PXE infrastructure is serving this node's MAC address.
3. Once booted, confirm SSH reachability on the configured port.
4. Re-run discovery to clear drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used during PXE boot to deliver kernel images. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed storage systems. |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what is actually observed on the machine (`detected`). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`). |
| **SeaweedFS** | An open-source distributed object store providing S3-compatible storage with horizontal scalability. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable config files rather than manual processes. |
| **RAM disk** | A block of volatile memory (RAM) treated as a disk drive; data is lost on reboot. |
| **Ansible** | An automation tool that configures and deploys software across multiple machines using YAML playbooks. |
| **Telemetry** | Automated collection of runtime metrics and state from cluster nodes for monitoring and drift detection. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:25 AM EST.*
