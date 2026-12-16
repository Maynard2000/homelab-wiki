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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service declared in the node's profile. No future services are planned.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This node does not run any LLM or inference workloads.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible orchestrator** for the entire fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration management across all registered hosts.

The `profile_infra.yaml` file serves as the declarative state manifest. It uses a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, defined and detected states are fully aligned with zero drift.

### Systemd Units

The node runs one systemd-managed service:

- **`raphael-web.service`** — binds to port `8090`, state `enabled` (starts on boot), currently `running`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

### Playbook & Inventory Integration

As the orchestrator node, `ai-master` reads from `inventory.json` and writes state to `profile_infra.yaml`. The schema version is `1.0`, and the last inventory snapshot was taken at `2026-12-03T13:50:21Z`. All other nodes in the fleet reference their own `${INVENTORY.<node>.<field>}` variables, but the playbooks that consume them are executed from `ai-master`.

### Drift Monitoring

The node's drift status is `none` across all dimensions:

- **Status**: defined `active`, detected `active` ✓
- **Roles**: both `control-plane` and `ansible-orchestrator` match ✓
- **Services**: `raphael-web` defined and detected as running ✓

This clean state means no reconciliation playbooks are needed for this node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.lan`) that uniquely identifies a node on the network. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **Drift** | The difference between *defined* intent (what should be) and *detected* reality (what is). Zero drift means the system matches its specification. |
| **Orchestrator** | A node or tool that automates the configuration and management of other machines — here, Ansible running from `ai-master`. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target hosts. |
| **Inventory** | A JSON or YAML file listing all managed hosts, their addresses, and connection details. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel workloads like AI inference. |
| **LLM** | Large Language Model — an AI model (e.g., Qwen, Llama) that generates text; hosted on inference nodes, not here. |
| **x86_64** | The 64-bit processor architecture used by most Intel/AMD desktop and server CPUs. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port `8090`. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:19 PM EST.*
