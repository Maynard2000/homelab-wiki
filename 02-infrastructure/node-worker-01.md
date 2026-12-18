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

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS image is delivered via network boot. Alpine Linux is chosen for its tiny footprint (~5 MB netboot image), musl libc, and minimal package surface — ideal for a RAM-only workload runner.

### Endpoint & Registration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The node is **not yet registered** in the cluster's discovery registry. This explains the `unreachable` detected status — the telemetry collector (`lab-runner/telemetry_payload.py`) cannot reach or identify the node until registration is complete.

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role of `seaweedfs-volume` signals a planned transition: once the node is online and stable, it will host SeaweedFS volume servers, contributing distributed, S3-compatible object storage to the cluster. This would complement existing services on other nodes (e.g., Qdrant vector search on `agx-orin`, llama-server inference on `maynard-Z170N-Gaming-5`).

### Services

No services are currently defined, detected, or planned in the `services` block. The `future` services array is also empty, meaning any SeaweedFS service units will need to be added to `profile_infra.yaml` when that role is activated.

---

## Deployment & Wiring

### Bringing the Node Online

Since `worker-01` is currently unreachable and unregistered, the bring-up sequence follows the cluster's standard service bring-up SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`):

1. **Network boot** — Configure PXE/DHCP to serve the Alpine netboot image to the node's MAC address. Ensure the TFTP/HTTP boot server is reachable on the lab network.
2. **Inventory registration** — Add the node's real hardware specs, IP, and SSH port to `~/homelab-iac/inventory.json` so that `${INVENTORY.worker-01.*}` templates resolve correctly.
3. **Profile render** — Run the IaC pipeline to render `profile_infra.yaml` with resolved values. Verify the node block shows `registered: true`.
4. **Discovery & telemetry** — Once the node is reachable, the telemetry collector (`lab-runner/telemetry_payload.py`) will pick it up during its next `collect_telemetry()` pass. The `build_topology_json()` function reads `inventory.json`, merges metadata, and produces the topology map used by dashboards.
5. **Drift resolution** — After successful discovery, the `detected` status should flip from `unreachable` to `active`, and drift should clear to `none`.

### Ports & systemd

No ports or systemd units are currently defined for `worker-01`. When the `seaweedfs-volume` role is activated, the following will need to be added to the node's `services.defined` block in `profile_infra.yaml`:

- A `seaweedfs-volume` service entry with its port, unit name (e.g., `seaweedfs-volume.service`), and state (`enabled`).
- Corresponding systemd unit files deployed to the node (or baked into the netboot image).

### Playbooks & Automation

The node's configuration is managed declaratively through `profile_infra.yaml`. Any Ansible playbooks or deployment scripts that target `worker-01` should reference the node by its inventory key and resolve endpoints through the same `${INVENTORY.worker-01.*}` variables. This ensures consistency whether the node is being provisioned for the first time or re-imaged after a reboot.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. The node downloads its OS image over the network before any storage is available. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task. In this context, the service bring-up SOP defines the steps to safely add a new node or service to the cluster. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure (servers, networks, services) through machine-readable definition files rather than manual processes. Here, `profile_infra.yaml` and `inventory.json` serve as the IaC source of truth. |
| **Drift** | The difference between the *defined* (intended) state and the *detected* (actual) state of a node. Drift signals that something has changed — a node went offline, a service crashed, or a configuration was manually altered. |
| **SeaweedFS** | An open-source, horizontally-scalable distributed file system with an S3-compatible API. It stores data as "volumes" across multiple nodes, making it suitable for object storage in a homelab or production cluster. |
| **Telemetry** | Automated collection of metrics and status data from nodes. In this homelab, `telemetry_payload.py` gathers runtime information (reachable services, loaded models, detected roles) and feeds it into topology dashboards. |
| **Netboot** | Network booting — the process of loading an operating system over a network. A diskless node has no local storage, so the entire OS lives in RAM after being fetched via PXE/TFTP/HTTP. |
| **RAM-only** | A system that runs entirely in volatile memory. All state is lost

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:02 PM EST.*
