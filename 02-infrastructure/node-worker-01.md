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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly in the profile.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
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

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the registration handshake with the cluster's discovery and telemetry pipeline. Until registration is complete, the node will not appear in topology maps or telemetry dashboards built by `lab-runner/telemetry_payload.py`.

### Roles

| Phase | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (observed) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work — a SeaweedFS volume server that would add distributed, S3-compatible object storage to the cluster.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This contrasts with nodes like `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server` on port `8080`).

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, `worker-01` relies on network boot (PXE/iPXE) to load its kernel and initramfs. The root filesystem is mounted as a RAM disk (tmpfs), and any persistent state must be handled externally — either via network-attached storage or by writing to a remote service once the node's future roles are active.

### Telemetry & Discovery Integration

The `lab-runner/telemetry_payload.py` script collects telemetry from all nodes in `inventory.json`. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

The telemetry collector iterates over each node's `services.defined` entries and appends any unit names to the expected-services list. Since `worker-01` has no defined services, its expected-services list remains empty. Once services are added to the profile, they will automatically appear in telemetry payloads on the next collection cycle.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) indicates one of:

1. The node is powered off or disconnected from the network.
2. The node has not completed PXE boot or network configuration.
3. The discovery agent on the node is not running or cannot reach the telemetry endpoint.

To resolve drift, verify physical/network connectivity, confirm PXE boot succeeds, and ensure the node can reach the cluster's discovery infrastructure. Once the node is reachable and its role badge is detected, the `detected` status should align with `defined`, and drift will clear.

### Playbook & IaC Integration

The node's configuration lives in `~/homelab-iac/profile_infra.yaml` under the `nodes.worker-01` key. Any changes to roles, services, or hardware specs should be made in this file (or in `inventory.json` for templated values) and propagated via the homelab's Ansible playbooks or deployment pipeline. The `iac_repo` is set to `~/homelab-iac`, and the `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) reflects the last time the inventory was captured.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, `worker-01` will run a SeaweedFS volume server process. This would involve:

- Defining a service entry in `profile_infra.yaml` (name, port, systemd unit, state).
- Ensuring the node has sufficient RAM for SeaweedFS's in-memory volume index.
- Configuring network storage or replication targets so volume data survives reboots (critical for a diskless node).
- Updating the telemetry payload to include the new service in expected-services tracking.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **IaC** | Infrastructure as Code — the practice of managing servers and networks through machine-readable config files (like YAML or JSON) rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, e.g., `worker-01.homelab.local`. |
| **Drift** | The mismatch between what the operator *intends* a system to look like (defined state) and what it *actually* looks like (detected state). Drift signals misconfiguration or downtime. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. "S3-compatible" means a system speaks the same API. |
| **tmpfs** | A temporary filesystem stored in RAM. Data is lost on reboot — ideal for diskless nodes that need fast, ephemeral scratch space. |
| **SeaweedFS** | An open-source distributed file system optimized for

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:44 AM EST.*
