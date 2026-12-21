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

Hardware specs are templated through the inventory system, pulling from `inventory.json` at runtime:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

This templating approach means worker-01's hardware profile is not hardcoded in `profile_infra.yaml`. The actual values live in `~/homelab-iac/inventory.json` and are resolved at build or discovery time. This is the same pattern used across all cluster nodes, keeping the IaC profile portable across hardware revisions.

### Endpoint

Network identity is also inventory-driven:

| Field | Source Variable |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | `diskless-alpine-worker` |
| Future | `seaweedfs-volume` |

The defined and detected roles are identical, confirming zero drift. The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml` — future roles represent planned work only.

### Services

Worker-01 has **no services** in any category:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

This is a deliberate design choice. The node is a raw compute target. When workloads are assigned, they will appear first in the `future` list, then be promoted to `defined` once deployed, and finally show up in `detected` once running.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script processes worker-01 through the standard pipeline. For nodes without explicit metadata, it applies a default:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

Since worker-01 has no defined services, the `expected_services` list remains empty. The telemetry collector (`collect_telemetry()`) will still probe the node for reachability and basic health, feeding into the topology JSON built by `build_topology_json()`.

---

## Deployment & Wiring

### Registration

Worker-01 is registered (`registered: true`) in the cluster inventory. Registration means the discovery pipeline can reach it and the IaC profile tracks it. The node's entry in `profile_infra.yaml` is the authoritative source of intent.

### Network Boot & Diskless Operation

As a diskless Alpine node, worker-01 relies on network boot (PXE/iPXE). The boot process loads a minimal Alpine image into RAM. No [systemd](/glossary#systemd) units or persistent services are configured at this time. When services are eventually deployed, they would follow the cluster's standard pattern:

1. Define the service in `profile_infra.yaml` under `services.defined` with `name`, `port`, `unit`, and `state`.
2. Deploy the unit file to the node (via [Ansible playbook](/glossary#ansible-playbook) or similar).
3. Enable and start the unit.
4. Discovery confirms the service appears in `services.detected` with `state: running`.

### Planned: SeaweedFS Volume

The `future` role `seaweedfs-volume` signals that worker-01 is earmarked to host a SeaweedFS volume server. SeaweedFS provides S3-compatible object storage with erasure coding and replication. When activated, this would involve:

- Installing the [SeaweedFS](/glossary#seaweedfs) volume server binary
- Configuring a systemd unit (e.g., `seaweedfs-volume.service`)
- Registering the service in `profile_infra.yaml` under `services.defined`
- Opening the relevant port for volume traffic

No ports, units, or playbooks are currently wired for this role.

### Drift Monitoring

The cluster's drift detection compares `defined` vs. `detected` states. For worker-01, both are `active` with no drift. The `loaded_models` list is empty, confirming no inference workloads are running on this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol for booting a computer over the network without a local OS or disk. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable config files rather than manual processes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.lab.local`). |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a compatibility standard. |
| **RAM** | Random Access Memory — volatile memory; diskless nodes run entirely from RAM. |
| **Drift** | The difference between operator-defined intent (`defined`) and machine-observed reality (`detected`). Zero drift means they match. |
| **SeaweedFS** | An open-source distributed storage system providing S3-compatible object storage with horizontal scalability. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files for services. |
| **Unit** | A systemd configuration file that defines a service, mount, timer, or other system resource. |
| **Telemetry** | Automated collection of metrics and state data from nodes for monitoring and topology mapping. |
| **TLA** | Three-Letter Acronym — a short abbreviation formed from initial letters (e.g., RAM, PXE). |
| **Ansible** | An automation tool used for configuration management and application deployment across nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:53 PM EST.*
