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

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none — node unreachable)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. SeaweedFS is a distributed, S3-compatible object store. When activated, `worker-01` would hold volume servers that replicate data across the cluster, providing durable blob storage decoupled from any single node's disk.

### Services

No services are currently defined, detected, or planned in the `services` block. The node is intentionally blank — a clean slate for workload assignment.

---

## Deployment & Wiring

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet been onboarded into the active Ansible inventory or discovered by the telemetry pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, which are both `registered: true`.

### Telemetry & Discovery

The telemetry collector (`lab-runner/telemetry_payload.py`) reads `inventory.json` and attempts live SSH probes. Because `worker-01` is unreachable, the telemetry pipeline records no detected roles or services. The `build_topology_json()` function will include the node in the topology graph but with empty service and role arrays on the detected side.

### Drift Resolution

Drift is present because `status.defined` is `active` but `status.detected` is `unreachable`. To resolve:

1. **Verify network boot** — confirm PXE/DHCP is serving the Alpine diskless image to the node's MAC address.
2. **Check SSH reachability** — ensure the IP in `inventory.json` is correct and the node is powered on.
3. **Re-run discovery** — trigger the telemetry collector to refresh `detected` state.

Once the node comes online and reports its role badge, drift should clear automatically on the next discovery cycle.

### Planned SeaweedFS Integration

When the `seaweedfs-volume` role is activated, expect:

- A new service entry in `profile_infra.yaml` under `worker-01.services.defined` with a SeaweedFS volume server unit and port.
- Corresponding systemd unit deployment via Ansible playbook.
- Potential firewall rule updates to expose the volume port to cluster peers.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at power-on. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same HTTP API for storing and retrieving blobs. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `worker-01.lab.local`). |
| **Drift** | A mismatch between *defined* intent (what the operator wants) and *detected* reality (what the machine actually reports). Drift signals misconfiguration or downtime. |
| **SeaweedFS** | An open-source distributed object store designed for small files at scale. It provides an S3-compatible API and replicates data across volume servers. |
| **Diskless** | A node with no local boot drive. It loads its entire OS into RAM over the network, making it stateless — a reboot wipes all local changes. |
| **Ansible** | An automation tool that configures machines by running declarative "playbooks" over SSH. The homelab uses it to deploy services and enforce desired state. |
| **Telemetry** | Automated collection of runtime data (uptime, services, roles) from cluster nodes, used to detect drift and build topology maps. |
| **RAM** | Random-Access Memory — volatile working memory. On a diskless node, the entire OS and all transient data live here. |
| **MAC** | Media Access Control address — a unique hardware identifier burned into a network interface, used by DHCP/PXE to identify which image to serve. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:03 PM EST.*
