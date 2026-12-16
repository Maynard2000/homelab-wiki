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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` DRY — a single source of truth for IPs, RAM, OS, and init system.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` mismatches trigger drift alerts.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically merge any `expected_services` from the node's inventory entry into the topology JSON. When services are added to `profile_infra.yaml`, they will appear in the next telemetry sweep without manual intervention.

---

## Deployment & Wiring

### Registration Status

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been onboarded into the Ansible inventory or the discovery/telemetry loop. Contrast with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and actively reporting.

### Bringing the Node Online

To resolve the current drift and bring `worker-01` into active service:

1. **Network boot** — Ensure PXE/DHCP is configured for the node's MAC address so it can boot its diskless Alpine image.
2. **Inventory entry** — Populate `~/homelab-iac/inventory.json` with the node's real IP, SSH port, FQDN, hardware model, RAM, OS, init, and Docker fields.
3. **Register in profile** — Flip `registered: true` in `profile_infra.yaml` once the node is reachable.
4. **Discovery sweep** — Run the telemetry collector (`telemetry_payload.py`) to confirm the node is detected and its role badge matches `diskless-alpine-worker`.

### Ports & systemd

No ports are currently allocated. When the `seaweedfs-volume` role is activated, expect a new service entry with a dedicated port and a corresponding systemd unit (following the pattern of other nodes, e.g., `qdrant.service` on port `6333`, `llama-server.service` on port `8080`).

### Playbooks

No Ansible playbooks are currently targeted at `worker-01`. Once registered, it will inherit any cluster-wide playbooks that match its role badge. The `diskless-alpine-worker` badge will need a matching playbook or role definition in the IaC repo to provision workloads.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **RAM** | Random-Access Memory — volatile memory; data is lost on power-off. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.homelab.local`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access. |
| **DRY** | Don't Repeat Yourself — a design principle to avoid redundancy by centralizing values. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely used as a compatibility standard. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. |
| **Telemetry** | Automated collection of runtime metrics and status from nodes. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **SeaweedFS** | An open-source distributed object store offering S3-compatible APIs with horizontal scaling. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and busybox. |
| **Diskless** | A node with no local storage; the OS and data live in RAM or on remote mounts. |
| **Ansible** | An automation tool for configuration management and application deployment. |
| **MAC address** | Media Access Control address — a unique hardware identifier for a network interface. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically to network devices. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:55 AM EST.*
