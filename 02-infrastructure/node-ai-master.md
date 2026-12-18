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

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing Raphael dashboard — the web UI through which the homelab owner interacts with the fleet. No other services are defined, detected, or planned.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality — refreshed by discovery.
- **Future** (`active`): Planned state — excluded from drift calculations.
- **Drift**: `none` — all three states agree.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node target all registered fleet members. The `profile_infra.yaml` file serves as the declarative intent document — it defines what each node *should* look like, and discovery processes compare that against what is *actually* running.

### Service Deployment

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) listening on port `8090`. It is set to `enabled` (starts on boot) and confirmed `running` by detection. No future services are planned for this node.

### Fleet Position

`ai-master` is `registered: true` in the inventory. It is the only node that carries both the `control-plane` and `ansible-orchestrator` roles — no other machine in the fleet performs orchestration duties.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by ai-master |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by ai-master |
| `orin-nano` | (registered) | Managed by ai-master |
| `pihole` | (registered) | Managed by ai-master |

All configuration changes, service deployments, and inventory updates flow from `ai-master` outward via Ansible playbooks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The node responsible for orchestrating, configuring, and managing other nodes — as opposed to running workloads itself. |
| **Drift** | A mismatch between *defined* intent (what should be) and *detected* reality (what is). `none` means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.lan`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Inventory** | The JSON file (`inventory.json`) that lists all nodes, their addresses, credentials, and hardware specs. |
| **Orchestrator** | The role that issues commands and playbooks to other nodes, coordinating fleet-wide operations. |
| **Playbook** | An Ansible YAML file containing a list of tasks/roles to execute on target nodes. |
| **profile_infra.yaml** | The declarative intent document defining each node's expected hardware, roles, services, and state. |
| **Raphael** | The operator-facing web UI hosted on `ai-master` at port 8090, used to interact with the homelab. |
| **SSH** | Secure Shell — the encrypted protocol used for remote command execution and file transfer between nodes. |
| **systemd** | The init system and service manager for Linux; services are defined as `.service` unit files. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three characters (e.g., RAM, SSH, IaC). |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:39 AM EST.*
