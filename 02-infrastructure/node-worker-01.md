# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine intended to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data-migration concerns.

The node currently runs **no defined services** (`services.defined: []`, `services.detected: []`). It is a bare compute resource, ready to accept workloads as the cluster's needs evolve. Its `future` role of `seaweedfs-volume` indicates a planned expansion into distributed object storage, which would give the cluster a horizontally-scalable S3-compatible layer.

### Current Status

| Field | Value |
|---|---|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | diskless-alpine-worker |

Defined and detected states are fully aligned — **no drift is present**. The node is reachable by discovery, and its runtime role matches the operator-authored intent. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's bare state.

---

## Configuration & Components

### Hardware

Hardware specs are templated via the inventory variable system (`${INVENTORY.worker-01.*}`), meaning the actual model, RAM, OS, init system, and Docker availability are resolved at profile-render time from `~/homelab-iac/inventory.json`. This keeps `profile_infra.yaml` portable across heterogeneous hardware without hardcoding values.

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

| Field | Source Variable |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The defined and detected roles match exactly, confirming zero configuration drift. The future role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Services

| State | Services |
|---|---|
| Defined | *(none)* |
| Detected | *(none)* |
| Future | *(none)* |

No systemd units, containers, or network listeners are declared or observed. The telemetry collector (`telemetry_payload.py`) iterates `services.defined` to build an `expected_services` list; for worker-01 this list is empty, so no service-health checks are applied.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, worker-01 relies on network boot (PXE/iPXE) to load its [Alpine Linux](/glossary#alpine-linux) image into RAM. The specific boot infrastructure ([DHCP](/glossary#dhcp) relay, [TFTP](/glossary#tftp) server, iPXE menu) is managed outside this node's YAML definition — it lives in the boot-server configuration.

### Inventory Registration

The node is registered (`registered: true`) in the homelab inventory. The `profile_infra.yaml` schema references it via variable interpolation, and the inventory snapshot (`2026-12-03T13:50:21Z`) confirms its presence. The telemetry pipeline reads `inventory.json` to discover nodes and collect live state.

### Drift Detection

The homelab's state model uses three layers:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

For worker-01, defined and detected are identical across status, roles, and services. Drift is `none`. This means the discovery mechanism (likely SSH-based probing or agent telemetry) confirms the node is running exactly as declared.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, worker-01 will run a SeaweedFS volume server, providing distributed object storage (S3-compatible) to the cluster. This would require:

- A new service entry in `services.defined` with the appropriate unit name and port
- Network boot configuration to include [SeaweedFS](/glossary#seaweedfs) binaries or a container image
- Persistent volume mount or replication strategy (since the node is diskless, data would need to be replicated across multiple workers or written to remote storage)

No systemd units or Ansible playbooks are currently wired for this node. Deployment will be defined when the seaweedfs-volume role moves from `future` to `defined`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **iPXE** | An open-source network boot firmware, extending PXE with HTTP boot and scripting. |
| **S3** | Amazon Simple Storage Service — the de facto API standard for object storage; SeaweedFS implements an S3-compatible layer. |
| **Drift** | The difference between declared (defined) state and observed (detected) state. Zero drift means the node matches its intended configuration. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol often used during PXE boot to transfer initial boot images. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network; critical for diskless boot. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `worker-01.lab.local`). |
| **RAM disk** | A block of RAM treated as a disk drive; diskless nodes run their entire OS here, losing all state on reboot. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage, HDFS-like file systems, and volume management. |
| **Ansible** | An automation tool for configuration management and application deployment, commonly used in homelab IaC. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **systemd** | The init system and service manager used by most modern Linux distributions; manages unit files for services. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:33 PM EST.*
