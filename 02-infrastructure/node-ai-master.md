# Compute Node: ai-master

## Purpose & Architecture

`ai-master` is the **control plane and Ansible orchestrator** for the homelab. It is a standard x86_64 machine with no GPU accelerator, serving as the central management node that drives configuration, deployment, and service lifecycle across the fleet. Its primary responsibilities are issuing playbooks, managing inventory state, and hosting the Raphael web UI for the operator-facing dashboard.

Unlike the AI inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), `ai-master` carries no model workloads. Its `loaded_models` list is empty — its role is orchestration, not computation. All inference work is offloaded to the GPU-equipped nodes.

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

Hardware model, RAM, OS, init system, and Docker availability are dynamically resolved from `inventory.json` via variable interpolation in `profile_infra.yaml`. The node has no dedicated GPU — all inference work is offloaded to `agx-orin` (Jetson AGX Orin) and `maynard-Z170N-Gaming-5` (GTX 1080 Ti).

### Endpoint

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |
| Registered | `true` |

The node is fully registered in the inventory and reachable. All endpoint details resolve dynamically from `inventory.json`.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in the desired state and confirmed `running` in detected state, with zero drift.

### Loaded Models

None. The `loaded_models` list is empty. This is by design — `ai-master` is an orchestration node, not an inference node. Model workloads are assigned to:

- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` (tier-2 deep strategist)
- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` (tier-1 fast tactician)

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with state `enabled`, meaning it starts automatically on boot. The init system is resolved from inventory (`${INVENTORY.ai-master.init}`).

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | management access |

Port `8090` is the sole application-facing port. SSH access is used for Ansible orchestration and administrative operations.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the authoritative state manifest, using a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

### Drift Status

All dimensions report **drift: none**:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 | none |

This clean state means the node is operating exactly as intended with no configuration divergence.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`, schema version `1.0`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `ai-master.homelab.local`) that uniquely identifies a node on the network. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **Ansible** | An automation tool that uses YAML-based playbooks to configure and manage multiple machines from a central orchestrator node. |
| **Drift** | The difference between *defined* state (what you want) and *detected* state (what's actually running). Zero drift means perfect alignment. |
| **Control plane** | The management layer of a system — the node responsible for directing, configuring, and monitoring other nodes rather than doing direct work. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference workloads. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |
| **inventory.json** | The central file that stores live addresses, hardware specs, and connection details for every node in the homelab. |
| **profile_infra.yaml** | The authoritative state manifest that declares each node's roles, services, and desired status using defined/detected/future semantics. |
| **Raphael** | The operator-facing web UI hosted on `ai-master` at port `8090`, serving as the dashboard for the homelab. |
| **Orchestrator** | The node or process that coordinates and automates tasks across multiple machines — in this case, `ai-master` running Ansible. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:29 AM EST.*
