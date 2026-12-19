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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model / Hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

| Field | Template |
|---|---|
| IP Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| **Defined** | `diskless-alpine-worker` |
| **Detected** | *(none — node unreachable)* |
| **Future** | `seaweedfs-volume` |

The `seaweedfs-volume` future role signals intent to add a distributed object-storage data node to the cluster. SeaweedFS provides an S3-compatible API with erasure-coded or replicated volume servers, making it a natural fit for a diskless worker that writes to remote or ephemeral backends.

### Services

No services are defined, detected, or planned at this time. The node is a blank slate.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not yet completed onboarding into the cluster's discovery and telemetry pipeline. Until registration is complete, the telemetry collector (`lab-runner/telemetry_payload.py`) will not include it in live topology builds, and the node will continue to show as `unreachable` in drift detection.

### Bringing the Node Online

Based on the cluster's standard patterns (see `profile_infra.yaml` and the Service Bringup SOP), the path to operational status involves:

1. **Network boot & inventory registration** — Ensure the PXE/DHCP infrastructure serves the correct Alpine image and that `inventory.json` contains a valid entry for `worker-01` with a reachable IP and SSH port.
2. **Set `registered: true`** — Once the node is reachable and verified, flip the registration flag in `profile_infra.yaml` so discovery and telemetry include it.
3. **Role assignment** — The `diskless-alpine-worker` role is already defined. If the node should also serve as a SeaweedFS volume server, promote `seaweedfs-volume` from `future` to `defined` and add the corresponding service entry (port, unit name, state).
4. **Service definition** — When services are added, follow the pattern used by other nodes: define `name`, `port`, `unit`, and `state` under `services.defined`, then let discovery populate `services.detected`.

### Drift Resolution

Current drift (`defined: active` vs. `detected: unreachable`) will clear once:

- The node is powered on and network-reachable.
- Discovery probes succeed (SSH on the configured port).
- Telemetry reports the node's actual state back to the inventory.

No systemd units or Ansible playbooks are currently associated with this node, as it has no defined services.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image via DHCP/TFTP before the OS loads. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means any system that speaks the same HTTP API for storing and retrieving objects. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain suffix. |
| **Drift** | The difference between what the operator *intends* (defined state) and what the machine *actually shows* (detected state). Drift signals misconfiguration, downtime, or unmanaged changes. |
| **SeaweedFS** | An open-source distributed object store that provides S3-compatible access with fast small-file performance. It uses "volume servers" to store data shards across multiple nodes. |
| **Diskless** | A machine with no local boot drive. It loads its OS into RAM over the network, meaning every reboot starts from a known-good image with zero accumulated state. |
| **Telemetry** | Automated collection of runtime metrics and status from nodes. In this homelab, `telemetry_payload.py` gathers live data to compare against the declared inventory. |
| **IaC** | Infrastructure as Code — the practice of declaring server configurations in version-controlled files (like YAML) rather than manually configuring each machine. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and diskless setups due to its ~5 MB base footprint. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:04 PM EST.*
