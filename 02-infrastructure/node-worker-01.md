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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the node definition.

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

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | *(none)* |
| Future | seaweedfs-volume |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`. Only `defined` vs. `detected` drives drift.

### Services

No services are defined, detected, or planned at this time. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When services are added, they will follow the same schema used by other cluster nodes (e.g., `agx-orin`):

```yaml
services:
  defined:
  - name: <service-name>
    port: '<port>'
    unit: <service>.service
    state: enabled
```

---

## Deployment & Wiring

### Registration State

The node is **not registered** (`registered: false`). This means it has not been onboarded into the cluster's discovery and management pipeline. To bring it online, the operator must:

1. **Add the node to `inventory.json`** — populate `worker-01` with concrete values for `ip`, `ssh_port`, `fqdn`, `hardware`, `ram_gb`, `os`, `init`, and `docker`.
2. **Set `registered: true`** in `profile_infra.yaml` once the node is reachable and verified.
3. **Run discovery** — the telemetry pipeline (`lab-runner/telemetry_payload.py`) will pick up the node on its next scan cycle, populate `detected` roles and services, and clear drift if reality matches intent.

### Telemetry Integration

The telemetry collector in `telemetry_payload.py` reads `inventory.json`, iterates all nodes, and merges metadata from `_merged_meta()`. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

The collector also walks `services.defined` to extract unit names or service names, appending them to `expected_services` for monitoring. Since `worker-01` has no defined services, its expected-services list remains empty.

### Drift Remediation

Drift is currently **present** because the node is `unreachable` at discovery time. Remediation steps:

1. **Verify network connectivity** — confirm the node can reach the discovery endpoint and that its IP/FQDN in `inventory.json` is correct.
2. **Confirm PXE boot** — ensure the diskless boot image is available and the node can fetch it.
3. **Re-run discovery** — once reachable, the next telemetry cycle should detect the node, populate `detected` roles, and set `drift: none` if the detected state matches `defined`.

### Ports & systemd

No ports are currently assigned. No systemd units are defined. When the `seaweedfs-volume` role is activated, the operator will need to:

- Define the SeaweedFS volume service in `profile_infra.yaml` under `services.defined` with the appropriate port, unit name, and `state: enabled`.
- Create the corresponding systemd unit on the node (or in its boot image).
- Update `inventory.json` if new ports or endpoints are required.

### Playbook Considerations

As a diskless node, `worker-01` does not persist configuration across reboots. Any Ansible playbooks or provisioning scripts must be idempotent and designed to run on every boot. The node's boot image (Alpine Linux) should include all necessary packages and configuration to self-register with the cluster on startup.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from the network instead of a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a specific machine (e.g., `worker-01.homelab.local`). |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a standard for distributed object stores. |
| **Drift** | The difference between `defined` (operator intent) and `detected` (machine reality). Drift means the node isn't matching its expected configuration. |
| **Diskless** | A node with no local storage for the OS; it boots into RAM over the network and discards all state on reboot. |
| **SeaweedFS** | An open-source distributed object storage system, often used as an S3-compatible alternative in homelab and edge clusters. |
| **systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Telemetry** | Automated collection of runtime data (service status, reachability, loaded models) used to populate the `detected` state and detect drift. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **RAM** | Random Access Memory — volatile memory; on a diskless node, the entire OS and workload run here. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:40 AM EST.*
