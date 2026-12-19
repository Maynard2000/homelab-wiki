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

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

| Field | Source |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current obligation.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically harvest any `expected_services` from the node's inventory entry and merge them into the topology JSON for dashboard consumption.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management plane. Until registration is complete, the node will remain in `unreachable` state during discovery sweeps, which explains the current drift.

### Bringing the Node Online

To resolve drift and bring `worker-01` into alignment:

1. **Network boot** — Ensure PXE/DHCP infrastructure serves the Alpine diskless image to the node's MAC address.
2. **Inventory entry** — Populate `~/homelab-iac/inventory.json` with the node's actual IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
3. **Profile render** — Run the IaC tooling to expand `${INVENTORY.worker-01.*}` templates into `profile_infra.yaml`.
4. **Discovery sweep** — Trigger a telemetry collection pass (`telemetry_payload.py`) to confirm the node is reachable and its detected state matches defined state.
5. **Service bringup** — If deploying `seaweedfs-volume` or other future services, follow the **Service Bringup SOP** (`homelab-iac/docs/runbooks/service-bringup-sop.md`) to define units, ports, and systemd states.

### Ports

No ports are currently defined. When services are added, they will follow the cluster convention of declaring `name`, `port`, `unit`, and `state` in the node's `services.defined` block.

### Systemd & Playbooks

Since the node is diskless and Alpine-based, service management will rely on either:

- **OpenRC** (Alpine's default init) — if `init` resolves to `openrc`
- **systemd** — if Docker or a custom image overrides the default

Playbooks or Ansible roles targeting `worker-01` should account for the ephemeral filesystem: any configuration written at runtime is lost on reboot and must be baked into the boot image or fetched via network config management.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **PXE** | Preboot Execution Environment — protocol for booting a machine over the network without a local disk |
| **RAM** | Random Access Memory — volatile memory; diskless nodes run entirely from this |
| **FQDN** | Fully Qualified Domain Name — complete hostname including domain suffix |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files |
| **SOP** | Standard Operating Procedure — documented step-by-step process for a recurring task |
| **Drift** | Mismatch between defined (intended) state and detected (actual) state of a node |
| **S3** | Simple Storage Service — AWS object-storage API standard; SeaweedFS provides an S3-compatible layer |
| **SeaweedFS** | Open-source distributed object storage system offering S3-compatible APIs with horizontal scaling |
| **OpenRC** | Dependency-based init system used by Alpine Linux as a lightweight alternative to systemd |
| **Telemetry** | Automated collection of runtime metrics and state data from cluster nodes |
| **MAC address** | Media Access Control address — unique hardware identifier used by DHCP/PXE to assign boot images |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:49 AM EST.*
