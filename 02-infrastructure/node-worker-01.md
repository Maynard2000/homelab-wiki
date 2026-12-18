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
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. When activated, this node would host SeaweedFS volume servers, contributing distributed, S3-compatible object storage to the cluster. This is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Services

No services are currently defined, detected, or planned at the service level. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will pick up any services added here and include them in topology reports and expected-service checks.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not been onboarded into the active discovery and management loop. Until registration is completed, the node will remain in `unreachable` status from the telemetry collector's perspective, and drift will persist.

### Bringing the Node Online

To resolve drift and activate `worker-01`:

1. **Network boot** — Ensure PXE/DHCP infrastructure is serving the Alpine diskless image to the node's MAC address.
2. **Inventory entry** — Confirm `inventory.json` contains a valid `worker-01` key with `ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, and `docker` fields populated.
3. **Registration** — Set `registered: true` in `profile_infra.yaml` (or via the IaC workflow) so the node enters the managed fleet.
4. **Discovery validation** — Run the telemetry collector in live mode (`build_topology_json(live=True)`) to confirm the node reports back with its `diskless-alpine-worker` role badge.

### Ports & systemd

No ports or systemd units are assigned. When services are added (e.g., a SeaweedFS volume server), they will follow the same pattern as other cluster nodes: a `name`, `port`, `unit` (systemd service file), and `state` (`enabled`) entry under `services.defined`.

### Playbooks & IaC

The node is managed through the `~/homelab-iac` repository. Configuration changes are made in `profile_infra.yaml` and `inventory.json`. Ansible playbooks or equivalent automation would handle OS provisioning, network boot setup, and service deployment once the node is registered and reachable.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as an industry standard for storing files via HTTP. |
| **IaC** | Infrastructure as Code — managing servers and networks through declarative config files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `worker-01.lab.local`). |
| **Drift** | A mismatch between what is *defined* (intended config) and what is *detected* (actual runtime state). |
| **SeaweedFS** | An open-source distributed storage system that provides S3-compatible object storage with horizontal scalability. |
| **RAM disk** | A portion of RAM treated as a block device — fast, but volatile (data lost on reboot). |
| **systemd** | The init system and service manager used by most modern Linux distributions; manages daemons via unit files. |
| **Telemetry** | Automated collection of metrics and state data from nodes for monitoring and reporting. |
| **State semantics** | The convention used in this homelab: `defined` = operator intent, `detected` = observed reality, `future` = planned work (excluded from drift). |

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:47 PM EST.*
