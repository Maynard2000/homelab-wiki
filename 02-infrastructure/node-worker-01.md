# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the declarative profile.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field likely resolves to an Alpine Linux netboot image. The init system and Docker fields are declared but no Docker services are defined — Docker may be available at runtime but is not yet leveraged.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The `registered: false` flag means the node has not yet completed its onboarding handshake with the cluster's discovery and telemetry pipeline. This is consistent with the `detected: unreachable` status — the control plane cannot reach it, so no runtime data is collected.

### Roles

| Phase | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (runtime) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition from a generic worker into a dedicated SeaweedFS storage volume node. When activated, this would add a distributed, S3-compatible object store to the cluster — useful for model artifacts, RAG document chunks, or backup targets.

### Services

No services are defined, detected, or planned at this time. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically merge any services added to the profile into the `expected_services` list during topology builds, so adding services later requires only a profile edit — no telemetry code changes.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux kernel and initramfs into RAM. The actual boot infrastructure (PXE server, DHCP relay, TFTP root) is managed outside this node's profile — typically on the cluster's primary network node.

### Bringing the Node Online

Since the node is currently **unreachable** and **unregistered**, the following steps are needed to resolve drift:

1. **Verify physical/network connectivity** — confirm the node is powered on, cabled, and can reach the DHCP/PXE server.
2. **Complete inventory registration** — update `~/homelab-iac/inventory.json` with the node's actual IP, SSH port, and FQDN so the templates resolve correctly.
3. **Set `registered: true`** in `profile_infra.yaml` once the node is reachable and the discovery agent can communicate with the control plane.
4. **Confirm role detection** — after boot, the discovery pipeline should detect the `diskless-alpine-worker` role and update `roles.detected` to match `roles.defined`, clearing drift.

### Ports & systemd

No ports are defined. No systemd units are declared. When the `seaweedfs-volume` role is activated in the future, the profile will need:

- A `seaweedfs` service entry with port, unit name, and state.
- The corresponding systemd unit file deployed to the node (or baked into the netboot image).
- Firewall rules to expose the SeaweedFS volume/data/filer ports.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) will clear automatically once the node boots, registers, and the telemetry collector (`telemetry_payload.py`) successfully polls it during the next `build_topology_json()` run. No manual drift override is needed — the system is designed to self-heal once connectivity is restored.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means any system that speaks the same HTTP API for storing and retrieving objects. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model fetches relevant documents from a store before answering, improving accuracy. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **Drift** | A mismatch between what the operator *intends* (defined state) and what the machine *actually does* (detected state). Drift signals misconfiguration or downtime. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with an S3-compatible API, designed for storing large numbers of small files. |
| **IaC** | Infrastructure as Code — the practice of managing servers and networks through declarative config files (like YAML) instead of manual setup. |
| **Initramfs** | Initial RAM File System — a temporary root filesystem loaded into memory during boot, used by diskless nodes to mount their real OS. |
| **systemd** | The default init system and service manager on most modern Linux distributions; it starts, stops, and monitors background services (daemons). |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used during PXE boot to deliver boot files to clients. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:02 AM EST.*
