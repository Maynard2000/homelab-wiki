# Compute Node: ai-master

## Purpose & Architecture

`ai-master` is the **control plane and Ansible orchestrator** for the homelab. It is a standard x86_64 machine with no GPU accelerator, serving as the central management node that drives configuration, deployment, and service lifecycle across the rest of the fleet. Its sole defined service is `raphael-web`, the web interface layer, running on port 8090.

Unlike the AI inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), `ai-master` carries no model workloads. Its `loaded_models` list is empty. This is intentional: the node's role is orchestration, not computation. It issues playbooks, manages inventory state, and hosts the Raphael web UI that provides the operator-facing dashboard.

### Role Summary

| Role | Status | Notes |
|---|---|---|
| `control-plane` | defined & detected | Active |
| `ansible-orchestrator` | defined & detected | Active |
| future roles | none | No planned additions |

Drift status is **none** — defined intent matches detected reality across all dimensions (status, roles, services).

## Configuration & Components

### Hardware Profile

| Spec | Value |
|---|---|
| Architecture | `x86_64` |
| Accelerator | none |
| RAM | `${INVENTORY.ai-master.ram_gb}` |
| OS | `${INVENTORY.ai-master.os}` |
| Init system | `${INVENTORY.ai-master.init}` |
| Docker | `${INVENTORY.ai-master.docker}` |

Hardware model, RAM, OS, init system, and Docker availability are resolved dynamically from `inventory.json` via variable interpolation in `profile_infra.yaml`. The node has no dedicated GPU — all inference work is offloaded to `agx-orin` (Jetson AGX Orin) and `maynard-Z170N-Gaming-5` (GTX 1080 Ti).

### Service: raphael-web

The single service on this node:

| Property | Value |
|---|---|
| Name | `raphael-web` |
| Port | `8090` |
| Unit | `raphael-web.service` |
| State | enabled (defined) / running (detected) |

This is the operator-facing web dashboard for the Raphael homelab system. It is managed as a systemd unit (`raphael-web.service`) and is set to `enabled`, meaning it starts automatically on boot. The detected state confirms it is currently running on port 8090.

### Endpoint & Connectivity

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve from `inventory.json`. SSH access is the primary remote management channel, used by the Ansible orchestrator role to push playbooks to other nodes.

### State Semantics

The node follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined**: Operator-authored intent; authoritative. Both roles and services are explicitly declared.
- **Detected**: Machine-observed reality; read-only, refreshed by discovery. Both roles and the service are confirmed running.
- **Future**: Planned work; excluded from drift calculations. Currently empty — no planned additions.

Drift is calculated by comparing `defined` against `detected`. For `ai-master`, drift is **none** across all dimensions.

## Deployment & Wiring

### Systemd Unit

`raphael-web` runs as `raphael-web.service` under systemd. The unit is set to `enabled` state, ensuring it starts at boot. The init system for this node is resolved dynamically via `${INVENTORY.ai-master.init}`.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| `raphael-web` | `8090` | HTTP |

Port 8090 is the only exposed service port on `ai-master`. No inference ports (8080, 8002, 6333) are present — those belong to `agx-orin`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

### Fleet Context

`ai-master` sits at the top of the node hierarchy as the management brain. The other registered nodes it orchestrates:

| Node | Role | Accelerator |
|---|---|---|
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `orin-nano` | registered | (see node page) |
| `pihole` | registered | none |

None of these nodes carry the `control-plane` or `ansible-orchestrator` roles — that responsibility is exclusive to `ai-master`.

### Drift Monitoring

The node's drift status is checked across three axes:

1. **Status drift**: `defined: active` vs `detected: active` → **none**
2. **Role drift**: defined roles match detected roles exactly → **none**
3. **Service drift**: `raphael-web` defined and running on port 8090 → **none**

No remediation is required. If drift were detected, the Ansible orchestrator role on this node would be the mechanism to reconcile intent against reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool used here to configure and manage servers across the homelab via declarative playbooks. |
| **Control Plane** | The management layer of a system — the node responsible for orchestrating, configuring, and monitoring other nodes rather than doing direct workload computation. |
| **Drift** | The difference between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Zero drift means intent and reality are aligned. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name that uniquely identifies a node on the network (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. `ai-master` has none; other nodes do. |
| **HTTP** | HyperText Transfer Protocol — the protocol used by `raphael-web` to serve its dashboard over port 8090. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files (like `profile_infra.yaml`) rather than manual configuration. |
| **Orchestrator** | The component or node that coordinates and automates the deployment and configuration of other systems. On this homelab, `ai-master` fulfills this role via Ansible. |
| **SSH** | Secure Shell — the protocol used for encrypted remote terminal access to a node. Each node's SSH port is defined in `inventory.json`. |
| **Systemd** | The init system and service manager used on Linux. Services like `raphael-web.service` are managed as systemd units that can be enabled, started, and monitored. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three letters (e.g., GPU, SSH, IaC). |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. `ai-master` uses this architecture, unlike `agx-orin` which uses `aarch64

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:13 AM EST.*
