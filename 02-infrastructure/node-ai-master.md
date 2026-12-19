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

The endpoint block is registered (`registered: true`) and resolved at runtime from the inventory source at `~/homelab-iac/inventory.json`.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the Raphael web UI — the operator-facing dashboard for the homelab. It is the only service on this node, reinforcing its role as a lightweight control plane rather than a workload host.

### State Semantics

The node's status block follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality — refreshed by discovery.
- **Future** (`active`): Planned state — excluded from drift calculations.

All three states agree, yielding **drift: none**. No remediation is required.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible orchestrator for the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory snapshot is timestamped `2026-12-03T13:50:21Z`. Playbooks authored on this node target all registered nodes in the inventory.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |
| `8090` | raphael-web | HTTP |

Only two ports are relevant: SSH for remote administration and Ansible connectivity, and port `8090` for the Raphael web dashboard. No inference ports (e.g., `8080` for llama-server) are present on this node.

### Systemd Units

The single service unit is `raphael-web.service`, managed by the node's init system (resolved dynamically from inventory). The unit is set to `enabled`, ensuring it starts on boot.

### Relationship to Other Nodes

`ai-master` does not run inference workloads but orchestrates the nodes that do:

| Node | Role | Accelerator |
|---|---|---|
| `agx-orin` | edge-ai-worker | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | GTX 1080 Ti |

Configuration changes, service deployments, and inventory updates flow from `ai-master` outward via Ansible playbooks. The `profile_infra.yaml` file serves as the single source of truth for node intent and is maintained on this node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control plane** | The management layer responsible for orchestrating and coordinating other nodes, as opposed to running workloads directly. |
| **Drift** | A mismatch between defined intent (what the operator wants) and detected reality (what the machine is actually doing). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The software that starts and manages processes on a machine (e.g., systemd, SysVinit). |
| **Inventory** | A structured file (`inventory.json`) containing connection details and hardware specs for all managed nodes. |
| **Orchestrator** | A system or role that coordinates the deployment and lifecycle of services across multiple machines. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Raphael** | The custom web UI/dashboard for this homelab, served by `raphael-web.service` on port `8090`. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **Systemd** | The most common init system and service manager on modern Linux distributions. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from the initial letters of a phrase. |
| **x86_64** | The 64-bit processor architecture standard for Intel and AMD CPUs, as opposed to ARM-based architectures like aarch64. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:55 PM EST.*
