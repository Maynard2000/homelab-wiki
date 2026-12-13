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
| State | enabled (defined), running (detected) |

This is the operator-facing web dashboard for the Raphael system. It is the only service bound to `ai-master`, reinforcing the node's role as a lightweight management endpoint rather than a workload host.

### Endpoint & Connectivity

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All connection details resolve from `inventory.json`. The node is registered (`registered: true`) and reachable via SSH for Ansible playbook execution.

## Deployment & Wiring

### Systemd Unit

The `raphael-web.service` unit is defined with `state: enabled`, meaning it starts automatically on boot. Detection confirms it is currently `running` on port 8090. No future services are planned for this node.

### Ansible Orchestration Role

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

### State Semantics

The homelab uses a three-state model across all nodes:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

On `ai-master`, all three states align — `defined: active`, `detected: active`, `future: active` — with zero drift. The `future` arrays for roles, services, and models are all empty, indicating no pending changes.

### Fleet Context

`ai-master` sits at the top of a three-tier architecture:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | tier-2-deep-strategist, edge-ai | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician, inference | GTX 1080 Ti |

The orchestrator does not run inference. It manages the nodes that do. Live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml` at runtime.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via SSH, using declarative YAML playbooks. |
| **Control plane** | The management layer responsible for orchestrating, monitoring, and configuring other nodes — as opposed to running workloads itself. |
| **Drift** | The difference between `defined` (intended) state and `detected` (actual) state. Zero drift means reality matches intent. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Inventory** | In Ansible, a structured list of managed nodes with their connection details, groupings, and variables. |
| **Orchestrator** | The component or node that initiates and coordinates automated tasks across other systems. |
| **Playbook** | An Ansible YAML file defining a set of tasks to execute on target nodes. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes. |
| **SSH** | Secure Shell — the encrypted protocol used for remote command execution and file transfer. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files like `raphael-web.service`. |
| **Unit** | A systemd unit file defines how a service starts, stops, and behaves (e.g., `raphael-web.service`). |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:46 AM EST.*
