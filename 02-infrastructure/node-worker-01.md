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
| IP Address | `${INVENTORY.worker-01.ip}` |
| SSH Port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster. Per the `state_semantics` in `profile_infra.yaml`, future roles are **excluded from drift calculations** — they represent planned work, not current intent.

### Services

No services are defined, detected, or planned at this time. The telemetry pipeline (`lab-runner/telemetry_payload.py`) will automatically harvest any `services.defined` entries and merge them into the expected-services list for topology reporting. Once services are added to the node's YAML block, they will appear in the next telemetry cycle without manual intervention.

---

## Deployment & Wiring

### Registration Status

The node is **not registered** (`registered: false`). This means it has not yet been onboarded into the cluster's discovery and management plane. Registration is the prerequisite for:

- SSH reachability and Ansible playbook targeting
- Telemetry collection by `lab-runner`
- Role assignment and service orchestration

### Drift Resolution

Drift is currently **present** because the defined state says `active` while the detected state says `unreachable`. The node is declared in intent but cannot be observed. To resolve drift:

1. **Verify network boot** — confirm PXE/DHCP is serving the Alpine diskless image to this node's MAC address.
2. **Check inventory.json** — ensure `worker-01` has valid `ip`, `ssh_port`, and `fqdn` entries.
3. **Set `registered: true`** — once the node is reachable and validated, flip the registration flag in `profile_infra.yaml`.
4. **Re-run discovery** — the telemetry collector should then detect the node and populate `roles.detected` and `services.detected`.

### Telemetry Integration

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` reads `inventory.json`, iterates all nodes, and merges metadata including role badges and expected services. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

Once services are defined in the node's YAML, the telemetry pipeline will pick them up automatically — it scans `services.defined` entries, extracts unit names or service names, and appends them to the expected-services list for topology output.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, expect the following additions to the node's YAML:

- A `services.defined` entry for the SeaweedFS volume server unit
- A port assignment for the volume server gRPC/HTTP endpoint
- A systemd unit file deployed via Ansible playbook
- Integration with the cluster's SeaweedFS master for volume registration

This would transform `worker-01` from a bare compute resource into a storage-contributing node, adding horizontally-scalable S3-compatible object storage to the homelab.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot an OS over the network without a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.lab.local`). |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a compatibility standard for self-hosted storage like SeaweedFS. |
| **Drift** | The mismatch between *defined* state (operator intent) and *detected* state (machine reality). Drift signals that a node is misconfigured, offline, or out of sync. |
| **Telemetry** | Automated collection of runtime data (service status, loaded models, reachability) used to populate the `detected` fields in the inventory. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed storage system providing S3-compatible object storage, HDFS-like file systems, and volume management. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through declarative, machine-readable configuration files (here, `profile_infra.yaml` and `inventory.json`). |
| **RAM Disk** | A block device residing in volatile memory (RAM). Diskless nodes like `worker-01` run their entire OS from RAM, discarding all state on reboot. |
| **gRPC** | Google Remote Procedure Call — a high-performance RPC framework used by SeaweedFS for inter-node communication. |
| **Ansible Playbook** | A YAML-defined sequence of automation tasks used to configure and manage remote nodes over SSH. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:19 PM EST.*
