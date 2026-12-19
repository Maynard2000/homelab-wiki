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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions directly into the node definition.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Role Definitions

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work only.

### Services

No services are currently defined, detected, or planned for this node. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This contrasts with peer nodes like `agx-orin` (qdrant, raphael-rag, llama-server) or `maynard-Z170N-Gaming-5` (llama-server), which carry active service stacks.

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery or orchestration layer. Registration would typically involve:

1. Adding the node's SSH key to the control plane's authorized keys.
2. Ensuring the node is reachable on its defined `ssh_port`.
3. Confirming discovery telemetry can poll the node and populate `detected` fields.

### Drift Resolution

Drift is currently **present** because the defined status is `active` but the detected status is `unreachable`. To resolve:

- Verify the node is powered on and network-connected.
- Confirm the IP and SSH port in `inventory.json` match the node's actual network configuration.
- Re-run discovery to refresh the `detected` state.

Once the node becomes reachable and its runtime state matches the defined intent, drift should clear to `none`.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects node metadata and telemetry. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

The script iterates over `services.defined` entries, extracting unit names or service names to build the expected services list. Since `worker-01` has no defined services, the expected list remains empty.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, the node will need:

- A SeaweedFS volume server binary or container.
- Network configuration for S3-compatible API access.
- Integration with the cluster's distributed storage topology.

No ports, units, or states are defined yet for this future role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol for booting a computer over a network without a local OS on disk. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed object stores. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a node. |
| **Drift** | A mismatch between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). |
| **Diskless** | A node that boots and runs entirely from network resources and RAM, with no persistent local storage. |
| **SeaweedFS** | An open-source distributed object storage system that provides an S3-compatible API with horizontal scalability. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Telemetry** | Automated collection and transmission of node status, metrics, and health data to a central monitoring system. |
| **RAM** | Random Access Memory — volatile memory used for running processes; data is lost on power-off. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:18 AM EST.*
