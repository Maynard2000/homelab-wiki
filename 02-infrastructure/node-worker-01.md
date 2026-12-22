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

Hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`) via variable substitution in `profile_infra.yaml`:

| Spec | Value (template ref) |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware details are resolved at boot time from the inventory file rather than hardcoded. The OS field resolves to Alpine Linux, and the init system is whatever the PXE-booted image provides (typically [OpenRC](/glossary#openrc) or BusyBox init).

### Endpoint

| Field | Template Reference |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

All three values are pulled from `inventory.json` at profile-render time. This means the node's IP can change between reboots (common with DHCP on diskless nodes) without requiring a profile edit — the inventory is the single source of truth.

### Services

The services block is empty across all three states:

- **Defined:** `[]` — no services are declared in the operator-authored intent.
- **Detected:** `[]` — discovery confirms nothing is running.
- **Future:** `[]` — no services are planned in the immediate roadmap.

This is intentional. `worker-01` is a raw compute slot. When a workload is assigned, the operator adds service entries (name, port, unit, state) to the `defined` block, and the telemetry pipeline will begin tracking them. The `build_topology_json()` function in `telemetry_payload.py` iterates over `services.defined` entries, extracting `unit` and `name` fields to build the expected-services list for drift detection.

### Role Roadmap

| State | Roles |
|---|---|
| Defined | diskless-alpine-worker |
| Detected | diskless-alpine-worker |
| Future | seaweedfs-volume |

The `seaweedfs-volume` future role signals that this node is earmarked to become a **SeaweedFS volume server** — a distributed, S3-compatible object store. When activated, it would run a `seaweed-fuse` or `seaweed-volume` systemd unit, accept data-plane traffic, and replicate across cluster peers. This role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

---

## Deployment & Wiring

### Network Boot

As a diskless node, `worker-01` has no local boot media. Deployment relies on:

1. **[PXE](/glossary#pxe) boot** — the node's NIC requests an IP via [DHCP](/glossary#dhcp), fetches a bootloader (iPXE or GRUB), and loads a kernel + [initramfs](/glossary#initramfs) over TFTP/HTTP.
2. **Initramfs overlay** — the Alpine mini-root filesystem is served via [NFS](/glossary#nfs), iSCSI, or an HTTP-based overlay. The node mounts this as its root filesystem.
3. **Inventory registration** — once booted, the node's IP and hostname are recorded in `inventory.json`, making it discoverable by the telemetry pipeline and Ansible.

### Ports & Firewall

Since no services are defined, **no inbound ports are expected**. The only network activity is:

- **DHCP** (UDP 67/68) during boot
- **TFTP/HTTP** for image retrieval during boot
- **SSH** on `${INVENTORY.worker-01.ssh_port}` for management access

When `seaweedfs-volume` is activated, expect new ports for the SeaweedFS volume server (default 8080 for volume, 9333 for master) to be added to the `defined` services block and opened in the firewall.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects node state via `collect_telemetry()` and merges it with metadata from `_merged_meta()`. For `worker-01`, the default metadata applies:

```python
default(host, {
    "role_badge": "WORKER",
    "purpose": "Cluster node.",
    "expected_services": []
})
```

Because `services.defined` is empty, the expected-services list remains `[]`. When services are added to the profile, the script automatically appends them to the expected list, enabling drift detection between declared and running services.

### Drift Monitoring

The `drift: none` status confirms that the node's detected state matches its defined state. The drift calculation compares:

- **Roles:** defined vs. detected (both `diskless-alpine-worker` ✓)
- **Services:** defined vs. detected (both `[]` ✓)
- **Status:** defined vs. detected (both `active` ✓)

Future roles and services are excluded from drift calculations, so the planned `seaweedfs-volume` role does not trigger a false positive.

### Playbook & Automation

No Ansible playbooks or systemd units are currently associated with `worker-01`. When the node is activated for a role (e.g., SeaweedFS), the standard service bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`) should be followed:

1. Define the service in `profile_infra.yaml` under `services.defined`.
2. Create the [systemd](/glossary#systemd) unit file on the node (or in a configuration management repo).
3. Enable and start the unit.
4. Verify detection via telemetry.
5. Confirm drift is `none`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over the network at startup. |
| **DHCP** | Dynamic Host Configuration Protocol — the network service that automatically assigns an IP address to a device when it joins the network. |
| **TFTP** | Trivial File Transfer Protocol — a simple,

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:53 PM EST.*
