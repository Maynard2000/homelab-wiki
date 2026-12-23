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

Hardware specs are templated through the inventory variable system (`${INVENTORY.worker-01.*}`), meaning the actual model, RAM, OS, init system, and Docker availability are resolved at render time from `inventory.json`. This keeps `profile_infra.yaml` portable across hardware revisions.

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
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

| Category | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (reality) | `diskless-alpine-worker` |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Services

Currently empty across all three states:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

No [systemd](/glossary#systemd) units, no [Docker](/glossary#docker) containers, no listening ports. The node is a clean slate.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot infrastructure (PXE/DHCP/TFTP or iPXE) to load its Alpine Linux kernel and initramfs into RAM. The specific boot server and image are managed outside `profile_infra.yaml` — likely in the DHCP/PXE configuration layer.

### Telemetry Integration

The telemetry pipeline (`lab-runner/telemetry_payload.py`) discovers `worker-01` and reports it as active. Because no services are defined, the `expected_services` list for this node will be empty. The script's default metadata assigns:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

This ensures the node appears in topology [JSON](/glossary#json) output without false-positive service expectations.

### Drift Monitoring

Drift is computed by comparing `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. For `worker-01`, both comparisons yield zero divergence. The status block confirms `drift: none`.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will need:

1. A systemd unit (e.g., `seaweedfs-volume.service`) added to `services.defined`
2. A port declaration (SeaweedFS volume server defaults to `8080`)
3. Persistent or replicated storage targets (contradicting the diskless model — likely using RAM-backed volumes or remote mounts)
4. Network wiring for S3-compatible [API](/glossary#api) access

### Playbooks & Automation

No Ansible playbooks or specific automation scripts are referenced for `worker-01` in the canonical files. Deployment is handled implicitly through the network boot mechanism and inventory registration. Any future service bringup would follow the cluster's **Service Bringup Standard Operating Procedure** (`homelab-iac/docs/runbooks/service-bringup-sop.md`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a host on the network. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard for distributed object storage. |
| **RAM** | Random Access Memory — volatile, fast memory that loses contents on power-off. |
| **Drift** | The difference between what the operator *intends* (defined) and what the machine *actually does* (detected). Zero drift = perfect alignment. |
| **SeaweedFS** | An open-source distributed object storage system designed for high performance with small files. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using exactly three letters (e.g., PXE, RAM). |
| **Init** | Initialization system — the first process started at boot (e.g., systemd, OpenRC) that manages all other services. |
| **iPXE** | A modern, open-source network boot firmware that extends PXE with scripting and HTTP boot support. |
| **Telemetry** | Automated collection and reporting of system metrics and state for monitoring and observability. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:13 PM EST.*
