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

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's current bare state.

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated via `${INVENTORY.worker-01.*}` variables, meaning the node's physical details (model, RAM, OS, init system, Docker availability) are resolved at deploy time from the central `inventory.json` rather than being hardcoded in the profile. This is standard practice for diskless nodes whose exact hardware may vary across re-imaging events.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

The node's network identity is also fully templated:

- **Address:** `${INVENTORY.worker-01.ip}`
- **SSH port:** `${INVENTORY.worker-01.ssh_port}`
- **FQDN:** `${INVENTORY.worker-01.fqdn}`

Because the node is diskless, its IP is likely assigned via DHCP or a PXE-boot-time configuration, making the templated approach essential — the address may change across reboots unless pinned in DHCP reservations.

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the full registration handshake with the cluster's discovery and telemetry systems. Contrast this with nodes like `maynard-Z170N-Gaming-5` and `orin-nano`, which are `registered: true` and have detected roles and services.

### Role Roadmap

| Phase | Role |
|---|---|
| **Defined** (intent) | `diskless-alpine-worker` |
| **Detected** (observed) | *(none)* |
| **Future** (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. This means the gap between defined and detected roles is the only drift signal currently tracked for this node.

### Telemetry Defaults

When `telemetry_payload.py` processes a node with no explicit metadata, it applies:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

It then iterates over any `services.defined` entries, extracting `unit` or `name` fields to build the `expected_services` list. Since worker-01 has an empty services list, its expected services remain `[]` — a clean baseline.

---

## Deployment & Wiring

### Network Boot & Diskless Operation

As a diskless Alpine node, worker-01 relies on network boot infrastructure (PXE/TFTP or iPXE) to load its kernel and initramfs. The entire root filesystem lives in RAM (typically via `tmpfs` or `rootfs.img` overlay). Key implications:

- **No persistent `/etc`** — all configuration must be injected at boot time (e.g., via kernel command line, DHCP options, or a configuration server).
- **No systemd persistence** — any services enabled at runtime vanish on reboot.
- **SSH keys** must be provisioned externally or the node must be re-keyed each boot cycle.

### Ports & Services

Currently, **no ports are defined or detected** for worker-01. When the planned `seaweedfs-volume` role is activated, expect new service entries with associated ports (SeaweedFS typically uses 8080 for volume serving, 9333 for the master). These will be added to `services.defined` in `profile_infra.yaml` and managed via systemd units or Docker containers.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) indicates the node is either powered off, disconnected, or not yet network-booted. To resolve:

1. **Power on / PXE boot** the node and confirm it obtains an IP.
2. **Verify SSH reachability** on the templated port.
3. **Confirm discovery** picks up the node and populates `detected` roles and services.
4. **Re-run telemetry** to clear drift in the next `profile_infra.yaml` snapshot.

### Playbook Integration

Worker-01's entry in `profile_infra.yaml` follows the same schema as all other nodes. Any Ansible playbooks or automation targeting the cluster will reference it by hostname `worker-01` and resolve its endpoint via the inventory variables. The `inventory_source` is `~/homelab-iac/inventory.json`, and the IaC repo lives at `~/homelab-iac`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The machine downloads a boot image via TFTP at startup. |
| **TFTP** | Trivial File Transfer Protocol — a simple, lightweight file transfer protocol often used during PXE boot to deliver kernel and initramfs files. |
| **iPXE** | An enhanced open-source PXE implementation that supports HTTP boot, iSCSI root, and more flexible scripting than legacy PXE. |
| **DHCP** | Dynamic Host Configuration Protocol — the network service that assigns IP addresses to devices automatically when they connect. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lan`), as opposed to just the hostname. |
| **SSH** | Secure Shell — a cryptographic protocol for remotely accessing and controlling a machine over a network. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard for distributed object storage interfaces. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual observed state). Drift signals misconfiguration or downtime. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **tmpfs** | A temporary filesystem that

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:33 PM EST.*
