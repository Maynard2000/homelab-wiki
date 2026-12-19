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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments.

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
| Defined (intent) | `diskless-alpine-worker` |
| Detected (runtime) | *(none — node unreachable)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` are compared.

### Services

No services are defined, detected, or planned for this node at present. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will populate `expected_services` from the `services.defined` list once entries are added.

---

## Deployment & Wiring

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been onboarded into the active Ansible inventory or discovery loop. Until registration is flipped to `true` and the node becomes reachable, no configuration management, service deployment, or health monitoring will apply.

### Bringing the Node Online

Based on the cluster's standard patterns (see `service-bringup-sop.md` and the `agx-orin` / `maynard-Z170N-Gaming-5` entries), the bring-up sequence would be:

1. **Network boot** — PXE boot the node with an Alpine Linux netboot image. The node should receive a DHCP lease and fetch its root filesystem over TFTP/HTTP.
2. **Inventory entry** — Ensure `inventory.json` contains a `worker-01` key with `ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, and `docker` fields populated.
3. **Profile render** — Run the IaC profile renderer so `profile_infra.yaml` resolves all `${INVENTORY.worker-01.*}` templates to concrete values.
4. **Set `registered: true`** — Flip the registration flag so discovery and Ansible can reach the node.
5. **Verify reachability** — Confirm SSH connectivity and that discovery telemetry reports the node as `detected: active`, clearing drift.

### Ports & systemd

No ports or systemd units are currently assigned. When the `seaweedfs-volume` role is activated, a corresponding service entry (with `name`, `port`, `unit`, and `state`) will be added under `services.defined`, and a systemd unit will be deployed via the cluster's standard playbook mechanism.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script assigns a default role badge of `WORKER` and purpose of `"Cluster node."` for any node not explicitly overridden. Once `worker-01` is reachable, the telemetry collector will pick up its live state and feed it into the topology JSON, enabling drift detection and dashboard visibility.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **RAM** | Random Access Memory — volatile memory; data is lost on power-off. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a compatibility standard. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lan`) identifying a host. |
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **Drift** | A mismatch between *defined* (intended) state and *detected* (actual) state on a node. |
| **SeaweedFS** | An open-source distributed object store offering an S3-compatible API, designed for high throughput. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol often used during network boot. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from initial letters (e.g., RAM, SSH). |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:25 AM EST.*
