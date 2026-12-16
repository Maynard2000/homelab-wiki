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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly into the node definition.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network connectivity is also templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (runtime) | *(none — unreachable)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. Only `defined` vs. `detected` mismatches trigger drift alerts.

### Services

No services are defined, detected, or planned at this time. The node is intentionally bare — a blank slate for workload assignment.

---

## Deployment & Wiring

### Registration State

The node is currently **not registered** (`registered: false`). This means it has not been onboarded into the active cluster discovery loop. To bring it online:

1. **Network boot** — Configure PXE/DHCP to serve the Alpine diskless image to the node's MAC address.
2. **Inventory entry** — Populate `~/homelab-iac/inventory.json` with the node's real IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
3. **Profile render** — Run the IaC pipeline to resolve `${INVENTORY.worker-01.*}` templates into `profile_infra.yaml`.
4. **Discovery** — Once reachable, the telemetry collector (`lab-runner/telemetry_payload.py`) will pick up the node and populate `detected` fields.

### Telemetry & Drift Detection

The telemetry pipeline in `telemetry_payload.py` reads `inventory.json`, merges node metadata (including `role_badge` and `expected_services`), and collects live telemetry. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty)

Since the node is unreachable, telemetry collection will fail silently, and the `detected` status will remain stale or empty — which is exactly what we see: `drift: present`.

### Ports & systemd

No ports are exposed. No systemd units are defined. When the node eventually runs services (e.g., a SeaweedFS volume server), those will be declared in the `services.defined` block with `name`, `port`, `unit`, and `state` fields, following the same pattern used by other cluster nodes like `agx-orin` (which defines `qdrant.service` on port 6333, `raphael-rag.service` on port 8002, and `llama-server.service` on port 8080).

### Playbooks & Automation

No Ansible playbooks or automation scripts are currently referenced for `worker-01`. The diskless nature of the node means traditional configuration management (e.g., Ansible push) may not apply — instead, all configuration is baked into the boot image or delivered via network-init scripts. Any future playbooks should account for the ephemeral filesystem and avoid assumptions about persistent state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual setup. |
| **Drift** | A mismatch between what the operator *intends* (`defined`) and what the machine *actually shows* (`detected`). |
| **SeaweedFS** | An open-source distributed object storage system that provides S3-compatible APIs with horizontal scalability. |
| **S3** | Simple Storage Service — Amazon's object storage API, now a de facto standard for file storage interfaces. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages startup, shutdown, and service lifecycle. |
| **RAM** | Random Access Memory — volatile memory; data is lost on power-off, which suits diskless ephemeral nodes. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. |
| **TLP** | Telemetry Payload — the data structure collected by `telemetry_payload.py` to report node health and service status. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:40 AM EST.*
