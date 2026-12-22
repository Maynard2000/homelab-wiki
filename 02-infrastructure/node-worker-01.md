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

Hardware specs are templated through the inventory system, pulling values from `inventory.json` at render time:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved dynamically from the inventory snapshot (`2026-12-03T13:50:21Z`). The Alpine Linux base image is intentionally minimal — no GUI, no bundled services, no package manager state to maintain.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All endpoint values are resolved from `inventory.json` via the `${INVENTORY.*}` variable substitution pattern used across `profile_infra.yaml`. This keeps the profile declarative and avoids hardcoding IPs that may change after a DHCP lease renewal or PXE re-provision.

### Services

The services block is empty across all three states:

- **Defined:** `[]` — no services are declared in the operator's intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no services are planned in the immediate roadmap.

This is by design. `worker-01` is a raw compute slot. When workloads are assigned, they will appear here first as `defined` entries (with `name`, `port`, `unit`, and `state` fields), then transition to `detected` once the service is actually running.

### Role Roadmap

| State | Role |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `seaweedfs-volume` future role signals a planned transition. When activated, this node would run a SeaweedFS volume server, contributing distributed object storage capacity to the cluster. This would be declared in `profile_infra.yaml` under `roles.future` and eventually promoted to `defined` once the service unit is authored and deployed.

---

## Deployment & Wiring

### Network Boot & Provisioning

As a diskless node, `worker-01` relies on network boot (PXE/iPXE) to load its Alpine Linux image into RAM on each startup. The boot process:

1. **[PXE](/glossary#pxe) request** — the node broadcasts a [DHCP](/glossary#dhcp) request, receives a boot image URL.
2. **Kernel + [initramfs](/glossary#initramfs) download** — Alpine's netboot image is fetched over TFTP/HTTP.
3. **RAM-only root** — the system mounts a [tmpfs](/glossary#tmpfs) root; no persistent writes occur.
4. **[SSH](/glossary#ssh) access** — once booted, the node is reachable via the SSH port defined in its inventory entry.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects telemetry from all registered nodes. For `worker-01`, since no explicit metadata overrides exist, the script applies its default:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

This means the topology JSON will show `worker-01` with a `WORKER` badge, zero expected services, and a generic purpose string. If the node's role is later refined in `profile_infra.yaml`, the telemetry pipeline will pick up the explicit metadata instead of falling back to defaults.

### Drift Monitoring

The `profile_infra.yaml` state semantics define drift as a mismatch between `defined` (operator intent) and `detected` (machine reality). For `worker-01`:

- **Defined status:** `active`
- **Detected status:** `active`
- **Drift:** `none`

No drift means the node is behaving exactly as declared. The discovery pipeline confirms the node is reachable, its role matches, and no unexpected services are running.

### Adding Services (Future)

When services are eventually assigned to `worker-01`, the deployment pattern follows the cluster convention seen on other nodes like `agx-orin`:

1. Declare the service in `profile_infra.yaml` under `services.defined` with `name`, `port`, `unit`, and `state: enabled`.
2. Author the corresponding [systemd](/glossary#systemd) unit file.
3. Deploy via [Ansible](/glossary#ansible) playbook or manual provisioning.
4. Discovery detects the running service, populating `services.detected`.
5. [Drift](/glossary#drift) calculation compares defined vs. detected — any mismatch triggers an alert.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. The node downloads its OS image over the network at startup. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry-standard interface for storing and retrieving data as objects (files + metadata) via HTTP. SeaweedFS provides S3-compatible storage. |
| **SSH** | Secure Shell — a cryptographic network protocol for securely accessing and managing remote machines over an unsecured network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including both the hostname and the domain suffix (e.g., `worker-01.lab.local`). |
| **Drift** | In this homelab's context, the difference between what the operator *intends* a node to look like (`defined`) and what the node *actually* looks like (`detected`). Zero drift means perfect alignment. |
| **Tmpfs** | Temporary file system — a filesystem that lives in RAM. Data is lost on reboot, making it ideal for diskless nodes that need fast, ephemeral storage. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files. It provides an S3-compatible API and is often used for object storage in homel

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:39 PM EST.*
