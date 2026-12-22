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

Hardware specs are templated through the inventory system, pulling from `inventory.json` at profile-render time:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved dynamically from the inventory snapshot (`2026-12-03T13:50:21Z`). The `profile_infra.yaml` schema uses these variables to keep the profile declarative and hardware-agnostic — the same YAML works regardless of which physical machine is PXE-booting as worker-01.

### Endpoint

| Field | Source |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three endpoint fields are inventory-driven, meaning the node's network identity is assigned at boot or by [DHCP](/glossary#dhcp) and recorded in the central inventory. This is essential for a diskless node — there is no local config to pin an address.

### Services

The services block is empty across all three states:

- **Defined:** `[]` — no operator-intended services.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no planned services yet (the `seaweedfs-volume` role is listed under `roles.future`, not `services.future`).

This is the only node in the cluster with a completely empty service manifest. For comparison, `agx-orin` runs three services (qdrant on `6333`, raphael-rag on `8002`, llama-server on `8080`), and `maynard-Z170N-Gaming-5` runs llama-server on `8080`. Worker-01 is intentionally blank.

### Role Lifecycle

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, it will require corresponding entries in `services.future` (SeaweedFS volume server unit, port, state) and likely a persistent data path — a notable architectural shift for a diskless node.

---

## Deployment & Wiring

### Network Boot & Registration

Worker-01 is registered (`registered: true`) in the cluster inventory. Its deployment lifecycle follows the diskless pattern:

1. **[PXE](/glossary#pxe) boot** — the node requests an address and fetches a minimal [Alpine Linux](/glossary#alpine-linux) image over the network.
2. **RAM-only root** — the OS loads into [tmpfs](/glossary#tmpfs); no local disk is mounted as root.
3. **Inventory registration** — the node's IP, SSH port, and FQDN are recorded in `inventory.json`, which feeds `profile_infra.yaml` via variable substitution.
4. **Discovery & telemetry** — the `lab-runner/telemetry_payload.py` script collects live telemetry, merges metadata, and builds the topology JSON. For worker-01, it applies the default badge (`WORKER`, purpose `"Cluster node."`) since no explicit metadata overrides exist.

### Ports & systemd

No ports are defined. No systemd units are declared. The node exposes only its SSH port (from inventory) for management access. There are no `*.service` files to manage, no `systemctl enable` steps, and no firewall rules beyond SSH.

### Playbooks & Automation

Worker-01 does not appear in any Ansible playbook targets or service bringup procedures documented in the `service-bringup-sop.md` runbook. Its deployment is entirely handled by the network boot process and inventory registration — no configuration management agent runs on it.

When the `seaweedfs-volume` role is activated, expect:

- A new `services.future` entry with a SeaweedFS volume unit and port.
- A persistent storage backend (network-attached or tmpfs-backed with replication).
- Addition to relevant [Ansible](/glossary#ansible) playbooks for [SeaweedFS](/glossary#seaweedfs) configuration.
- Updated `loaded_models` tracking if the volume server interacts with model storage.

### Drift Monitoring

The telemetry pipeline compares `defined` vs. `detected` states. For worker-01, both are `active` with `drift: none`. The `build_topology_json()` function in `telemetry_payload.py` reads the inventory, merges metadata, and produces the topology view — worker-01 appears as a healthy, idle node with no services and no drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. The node downloads its OS image over the network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name that uniquely identifies a node on the network (e.g., `worker-01.lab.local`). |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard. SeaweedFS provides an S3-compatible layer. |
| **DHCP** | Dynamic Host Configuration Protocol — the network protocol that automatically assigns IP addresses to devices when they join a network. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem. A diskless node uses this as its root filesystem; all data is lost on reboot. |
| **Drift** | The difference between operator-defined intent (`defined`) and machine-observed reality (`detected`). Zero drift means the node matches its expected state. |
| **Telemetry** | Automated collection of runtime data (status, services, roles) from nodes, used to build topology views and detect drift. |
| **SeaweedFS** | An open-source distributed object storage system designed for horizontal scalability, often used as an S3-compatible alternative.

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:16 AM EST.*
