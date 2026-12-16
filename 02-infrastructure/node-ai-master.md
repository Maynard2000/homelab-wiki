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

All endpoint values resolve at runtime from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing Raphael web dashboard. No other services are defined, detected, or planned for this node. The service is managed as a systemd unit (`raphael-web.service`) and is in `enabled` state, meaning it starts on boot.

### Loaded Models

None. The `loaded_models` array is empty. This node does not run any LLM or inference workloads.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered fleet nodes. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like (defined state), what it *actually* looks like (detected state), and what is *planned* (future state).

### Drift Detection

The state semantics in `profile_infra.yaml` use a three-state model:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, drift is **none** across all dimensions. The defined roles (`control-plane`, `ansible-orchestrator`) match detected roles exactly. The defined service (`raphael-web` on port `8090`) is confirmed running. Status is `active` in both defined and detected states.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the only application-level port. SSH access uses the port defined in inventory.

### Systemd Units

The node uses the init system defined in `${INVENTORY.ai-master.init}`. The single managed unit is:

- **`raphael-web.service`** — state: `enabled`, detected: `running`. This unit serves the Raphael web UI on port `8090`.

No other systemd units are declared for this node in the infrastructure profile.

### Inventory Registration

`ai-master` is registered (`registered: true`) in the fleet inventory. Its hardware specs, endpoint details, and service definitions are all parameterized through `inventory.json` variable interpolation, keeping the YAML manifest portable and environment-agnostic.

### Relationship to Other Nodes

| Node | Role | Relationship |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by `ai-master` |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by `ai-master` |
| `orin-nano` | registered | Managed by `ai-master` |
| `pihole` | DNS | Managed by `ai-master` |

`ai-master` does not participate in inference routing. It orchestrates the nodes that do.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.local`). |
| **Drift** | The difference between defined (intended) state and detected (actual) state. Zero drift means the system matches its specification. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **LLM** | Large Language Model — a neural network trained on text data, capable of generating and reasoning about language. |
| **RAM** | Random Access Memory — volatile working memory; capacity determines how many workloads a node can handle simultaneously. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access to a machine over a network. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage fleets of machines over SSH. |
| **Control Plane** | The management layer responsible for orchestrating, monitoring, and configuring other nodes — as opposed to the data plane, which handles actual workloads. |
| **Orchestrator** | A system or role that coordinates and automates the deployment and lifecycle of services across multiple machines. |
| **Inventory** | In Ansible, a structured list of managed nodes and their connection details; in this homelab, `inventory.json` is the single source of truth for host addresses, hardware specs, and service ports. |
| **Variable Interpolation** | The practice of embedding placeholders (like `${INVENTORY.ai-master.ip}`) in configuration files that are replaced with actual values at runtime from a data source. |
| **Unit** | In systemd, a file that defines a resource (service, mount, timer) and how it should be managed. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures like aarch64. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:16 AM EST.*
