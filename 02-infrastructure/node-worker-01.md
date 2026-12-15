# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — no hardcoded IPs, RAM sizes, or OS versions in the profile itself.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

Network identity is likewise templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Registration State

The node is marked `registered: false` in `profile_infra.yaml`. This means it has not yet completed the onboarding handshake with the cluster's discovery and telemetry pipeline. Compare with `maynard-Z170N-Gaming-5` and `orin-nano`, both of which carry `registered: true` and show healthy detected states.

### Role Roadmap

| Phase | Roles |
|---|---|
| Defined (now) | diskless-alpine-worker |
| Detected | *(none — unreachable)* |
| Future | seaweedfs-volume |

The `future` role is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. Only `defined` vs. `detected` mismatches trigger drift alerts.

---

## Deployment & Wiring

### Telemetry & Topology

The telemetry pipeline (`lab-runner/telemetry_payload.py`) builds a topology JSON from `inventory.json`. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty)

Because the node is unreachable, `collect_telemetry()` will not return live data for it. The topology builder will include the node in the JSON output but with no runtime observations.

### Bringing the Node Online

Since `worker-01` is currently unreachable with drift present, the standard path to resolve this is:

1. **Verify network boot** — confirm PXE/DHCP is serving the Alpine diskless image to the node's MAC address.
2. **Check inventory.json** — ensure `${INVENTORY.worker-01.ip}`, `ssh_port`, and `fqdn` resolve to a live, reachable endpoint.
3. **Set `registered: true`** — once the node is confirmed reachable and running, flip the registration flag in `profile_infra.yaml` so discovery and telemetry include it.
4. **Run discovery** — the next discovery cycle should populate `roles.detected` with `diskless-alpine-worker` and clear the drift flag.

### No Services to Wire

With `services.defined: []`, there are no systemd units, ports, or containers to configure on this node today. When the `seaweedfs-volume` role is activated, service definitions (unit name, port, state) will be added to the `services.defined` block following the same pattern used by other nodes — for example, `agx-orin` defines `qdrant` on port `6333`, `raphael-rag` on port `8002`, and `llama-server` on port `8080`.

### Drift Remediation Checklist

| Step | Action |
|---|---|
| 1 | Confirm node is powered on and network-booted |
| 2 | Validate inventory.json entries for worker-01 |
| 3 | SSH into node, confirm Alpine is running |
| 4 | Set `registered: true` in profile_infra.yaml |
| 5 | Re-run discovery; verify drift clears |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at power-on. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.homelab.local`) that uniquely identifies a machine on the network. |
| **Drift** | A mismatch between what the operator *intends* (`defined`) and what the machine *actually shows* (`detected`). Drift signals misconfiguration, downtime, or unmanaged changes. |
| **Diskless** | An operating mode where the machine has no local storage for the OS. It boots and runs entirely from RAM, fetching its image over the network. Rebooting wipes all state. |
| **SeaweedFS** | An open-source distributed object storage system that provides an S3-compatible API. As a `seaweedfs-volume` role, `worker-01` would store data chunks across the cluster. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. "S3-compatible" means any system that speaks the same HTTP API. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Services are defined as `.service` unit files and managed with `systemctl`. |
| **Telemetry** | Automated collection of runtime data (uptime, running services, loaded models) from cluster nodes, used for monitoring and topology mapping. |
| **IaC** | Infrastructure as Code — managing servers and network config through declarative files (like YAML/JSON) instead of manual setup, enabling version control and reproducibility. |
| **RAM** | Random Access Memory — volatile memory. A diskless node runs entirely in RAM; all data is lost on power-off. |
| **SSH** | Secure Shell — a protocol for encrypted remote login to a machine over the network. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:18 PM EST.*
