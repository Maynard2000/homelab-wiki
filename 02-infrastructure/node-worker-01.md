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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly in the manifest.

| Spec | Source Template |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory (GB) | `${INVENTORY.worker-01.ram_gb}` |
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

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` drives drift reporting.

### Services

No services are defined, detected, or planned in the current manifest. The node is intentionally service-free — it exists purely as a compute target. When workloads are assigned, they will be declared under `services.defined` with `name`, `port`, `unit`, and `state` fields, following the same pattern used on `agx-orin` (e.g., `qdrant.service` on port `6333`).

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management plane. Registration would typically involve:

1. Adding the node's SSH key to the control node's `authorized_keys`.
2. Ensuring the node's IP and SSH port are resolvable from the cluster network.
3. Confirming the telemetry agent can reach the node for status reporting.

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and merges it with live probe results. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

Because the node is currently unreachable, the telemetry collector cannot observe any runtime state. This is the root cause of the drift flag — the manifest says `active`, but discovery sees nothing.

### Drift Resolution

To clear drift, one of two paths must occur:

1. **Bring the node online** — power on the node, confirm network boot succeeds, and verify SSH connectivity. The next telemetry cycle should then detect the node and align `detected` with `defined`.
2. **Update the manifest** — if the node is intentionally decommissioned, set `status.defined` to `inactive` or remove the node entry entirely.

### Network Boot Considerations

As a diskless Alpine node, `worker-01` requires:

- A **PXE/DHCP server** on the local network to deliver the boot image.
- A **TFTP or HTTP boot source** hosting the Alpine netboot image.
- **RAM sufficient** to load the OS and any assigned workloads (no swap-to-disk fallback).

No systemd units, Ansible playbooks, or port mappings are currently associated with this node in the canonical files. Once services are assigned, they will follow the standard bringup SOP documented in `homelab-iac/docs/runbooks/service-bringup-sop.md`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine contacts a PXE server, downloads a boot image, and runs entirely from RAM. |
| **TFTP** | Trivial File Transfer Protocol — a simple, lightweight file-transfer protocol often used during network boot to deliver small files like kernel images. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lan`), including both hostname and domain suffix. |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what the machine is actually doing (`detected`). Drift signals that something has changed or a node is unreachable. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed object store that provides an S3-compatible API. A `seaweedfs-volume` role would make this node store chunks of data across the cluster. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure (servers, networks, services) through machine-readable configuration files rather than manual processes. |
| **RAM** | Random Access Memory — volatile, fast memory used by a running system. A diskless node relies entirely on RAM, meaning all state is lost on reboot. |
| **SSH** | Secure Shell — a cryptographic network protocol for securely accessing and managing remote machines over an unsecured network. |
| **Telemetry** | Automated collection and reporting of metrics or status data from remote systems, used here to detect whether nodes are alive and what services they are running. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:24 AM EST.*
