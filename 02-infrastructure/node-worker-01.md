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

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are defined, detected, or planned in the current manifest:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This contrasts with peer nodes like `agx-orin` (qdrant, raphael-rag, llama-server) or `maynard-Z170N-Gaming-5` (llama-server). `worker-01` is intentionally blank — a clean slate awaiting workload assignment.

---

## Deployment & Wiring

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which carry `registered: true`.

### Telemetry & Discovery

The telemetry collector (`lab-runner/telemetry_payload.py`) builds a topology JSON from `inventory.json` and live probes. Because `worker-01` is unreachable, it will appear in the topology with `status.detected: unreachable` and no observed services. The telemetry pipeline assigns a default role badge of `WORKER` and purpose `"Cluster node."` when no richer metadata is available — consistent with this node's current state.

### Bringing the Node Online

To resolve the drift and activate `worker-01`:

1. **Network boot** — ensure PXE/DHCP is serving the Alpine diskless image to the node's MAC address.
2. **Inventory registration** — populate `inventory.json` with the node's actual IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
3. **Profile render** — run the IaC pipeline to expand `${INVENTORY.worker-01.*}` templates into `profile_infra.yaml`.
4. **Set `registered: true`** — once the node is reachable and the inventory is populated, flip the registration flag.
5. **Discovery refresh** — allow the telemetry collector to probe the node and populate `roles.detected` and `services.detected`.

### Ports & systemd

No ports or systemd units are declared for `worker-01`. When services are eventually assigned (e.g., a SeaweedFS volume server for the `future` role), they will follow the same pattern as peer nodes: a named service entry with `port`, `unit`, and `state` fields, managed via systemd and declared in `profile_infra.yaml`.

### Playbooks

No Ansible playbooks or automation scripts are currently referenced for `worker-01` in the canonical files. Deployment automation will likely be added when the node's role is finalized and its service stack is defined.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **RAM** | Random Access Memory — volatile memory; data is lost on power-off. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`). |
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup. |
| **SOP** | Standard Operating Procedure — a documented step-by-step process for routine operations. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely used as a compatibility standard. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **Drift** | The gap between *defined* intent (what the config says) and *detected* reality (what the machine actually reports). |
| **SeaweedFS** | An open-source distributed object store offering S3-compatible APIs with horizontal scalability. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Telemetry** | Automated collection of runtime metrics and status from machines for monitoring and drift detection. |
| **Diskless** | A machine with no local storage for the OS; it boots and runs entirely from network-served images in RAM. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:38 AM EST.*
