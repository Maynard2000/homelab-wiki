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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — no hardcoded IPs, hostnames, or RAM sizes in the profile itself.

| Spec | Source Template |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

The node's network identity is also fully templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

`worker-01` is marked `registered: false` in `profile_infra.yaml`. This means the node has not yet completed its onboarding handshake with the cluster's discovery and telemetry pipeline. Compare this with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which are `registered: true` and reporting detected roles and services.

### Services

The services arrays are empty across all three states:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — no runtime services observed (consistent with unreachable status).
- **Future:** `[]` — no planned services yet, though the `seaweedfs-volume` role hints at future SeaweedFS volume server deployment.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose of `"Cluster node."` to any node not explicitly overridden. The `build_topology_json()` function reads `inventory.json`, merges metadata, and collects live telemetry when available. Because `worker-01` is unreachable, it will appear in topology output with stale or missing telemetry data.

---

## Deployment & Wiring

### Network Boot & Diskless Setup

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs into RAM. The actual boot configuration — DHCP relay, TFTP root, NFS root path — is managed outside `profile_infra.yaml` and lives in the network infrastructure layer (router DHCP config, PXE server, or equivalent).

### Bringing the Node Online

To resolve the current drift (defined: `active`, detected: `unreachable`):

1. **Verify physical/network connectivity** — confirm the node is powered on and has a valid DHCP lease.
2. **Complete registration** — set `registered: true` in `profile_infra.yaml` once the node is reachable and has been provisioned.
3. **Confirm discovery** — ensure the telemetry collector can reach the node's SSH endpoint (`${INVENTORY.worker-01.ip}:${INVENTORY.worker-01.ssh_port}`) so that detected state populates.
4. **Re-run discovery** — the next telemetry cycle should flip `detected` status to `active` and populate `roles.detected` with `diskless-alpine-worker`.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect a new entry in `services.defined` with a SeaweedFS volume server unit (e.g., `seaweedfs-volume.service`) and a designated port. This would transform `worker-01` from a bare compute node into a distributed storage participant, complementing the cluster's existing service topology on `agx-orin` (Qdrant on `6333`, Raphael-RAG on `8002`, llama-server on `8080`) and `maynard-Z170N-Gaming-5` (llama-server on `8080`).

### Drift Remediation Checklist

| Step | Action |
|---|---|
| 1 | Power-cycle or PXE-boot the node |
| 2 | Verify IP assignment matches inventory |
| 3 | SSH reachability test |
| 4 | Set `registered: true` in profile |
| 5 | Confirm telemetry pickup |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host on the network. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard for distributed, HTTP-based storage. |
| **Drift** | A mismatch between what the operator *defined* (intent) and what the machine *actually* reports (reality). |
| **Telemetry** | Automated collection of runtime metrics and state from nodes, used for monitoring and topology mapping. |
| **Init** | The first process started at boot (e.g., systemd, OpenRC) that manages all other services. |
| **RAM disk** | A portion of RAM used as if it were a block device — fast, but volatile (lost on reboot). |
| **SeaweedFS** | An open-source distributed file system optimized for storing large numbers of small files, with an S3-compatible API. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files rather than manual setup. |
| **TLA** | Three-Letter Acronym — a shorthand term made from the initial letters of each word (like "PXE" or "IaC"). |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:52 AM EST.*
