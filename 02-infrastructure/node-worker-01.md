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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — the YAML declares *what* a node needs, while `inventory.json` supplies *where* and *how much*.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS field likely references a minimal Alpine Linux image (e.g., `alpine` or `alpine-3.x-netboot`). The init system is almost certainly OpenRC, which is Alpine's default — lighter than systemd and well-suited to RAM-only environments.

### Endpoint & Network Identity

The node's network identity is fully templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is marked `registered: false`, meaning it has not yet been formally onboarded into the cluster's discovery and telemetry pipeline. This is consistent with its `unreachable` detected status — the cluster's telemetry collector (`telemetry_payload.py`) cannot reach it, so no runtime data flows back.

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (runtime) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Services

The node has **zero services** in any category:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

This is a clean slate. When services are eventually assigned (e.g., a SeaweedFS volume server unit), they will be declared in `profile_infra.yaml` with a `name`, `port`, `unit`, and `state`, following the same pattern used by other cluster nodes like `agx-orin` (which defines `qdrant`, `raphael-rag`, and `llama-server`).

---

## Deployment & Wiring

### Current State: Unreachable

The node is currently **unreachable** and **unregistered**. This means:

1. **No SSH access** is confirmed — the templated `ssh_port` may be correct, but the node is not responding.
2. **No telemetry** is flowing — `telemetry_payload.py` collects data from reachable nodes; `worker-01` is invisible to it.
3. **No systemd units or playbooks** are actively managing this node, since no services are defined.

### Bringing the Node Online

To resolve drift and bring `worker-01` into alignment with its defined `active` status:

1. **Verify network boot** — confirm PXE/DHCP is serving the Alpine image to the node's MAC address.
2. **Populate inventory.json** — ensure `worker-01` entries exist for `ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, and `docker`.
3. **Set `registered: true`** in `profile_infra.yaml` once the node is reachable and verified.
4. **Run discovery** — the telemetry pipeline should detect the node and update `detected` fields, clearing drift.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the deployment will follow the standard service pattern:

- Add a service entry under `worker-01.services.defined` with the SeaweedFS volume unit name, port, and `state: enabled`.
- Create a corresponding systemd (or OpenRC) unit on the node.
- Update `telemetry_payload.py`'s expected services list so drift detection covers the new unit.

### Telemetry Integration

The `telemetry_payload.py` script builds a topology JSON from `inventory.json` and live telemetry. For `worker-01`, the default metadata assigns `role_badge: "WORKER"` and `purpose: "Cluster node."` with an empty `expected_services` list. Once services are defined in `profile_infra.yaml`, the script's `_merged_meta()` function will automatically pick them up and include them in expected-service tracking.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.homelab.local`), as opposed to a short hostname. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for performing a task consistently. |
| **Drift** | The gap between what is *defined* (intended configuration) and what is *detected* (actual runtime state). Drift means the node isn't matching its declared intent. |
| **SeaweedFS** | An open-source distributed object storage system that provides S3-compatible storage with horizontal scalability. A "volume server" is the component that stores actual data blocks. |
| **OpenRC** | A dependency-based init system used by Alpine Linux. It's lighter than systemd and manages services through runlevels. |
| **RAM-only / diskless** | A computing model where the operating system and all working data reside in volatile memory (RAM). No writes go to persistent storage; everything is lost on reboot. |
| **Telemetry** | Automated collection and transmission of data from remote nodes — in this case, runtime status, service states, and loaded models — back to a central monitoring system. |
| **IaC**

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:57 PM EST.*
