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

This is the operator-facing Raphael dashboard — the web UI through which the homelab owner interacts with the fleet. No other services are defined, detected, or planned.

### State Semantics

The node's status block follows the homelab's three-state model:

| State | Value | Meaning |
|---|---|---|
| `defined` | `active` | Operator-authored intent |
| `detected` | `active` | Machine-observed reality |
| `future` | `active` | Planned state |
| `drift` | `none` | No divergence |

Because `defined` matches `detected` across status, roles, and services, `ai-master` is fully converged. No remediation playbooks are needed.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node target all registered fleet members. The `profile_infra.yaml` file serves as the declarative intent document — it defines what each node *should* look like, and discovery refreshes the `detected` state for drift comparison.

### Service Wiring

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) bound to port `8090`. It is set to `enabled`, meaning it starts on boot. No reverse proxy or additional port mappings are declared in the canonical files for this node.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in inference routing or model serving. Its `loaded_models: []` confirms zero model weight is resident on this node.

| Node | Role | GPU | Models |
|---|---|---|---|
| `ai-master` | control-plane | none | 0 |
| `maynard-Z170N-Gaming-5` | inference | GTX 1080 Ti | 1 |
| `agx-orin` | edge-ai-worker | Orin (nvgpu) | 1 |

### Drift & Remediation

With drift at `none`, no corrective playbooks are currently required. The node's `future` roles list is empty — no expansion is planned. If new roles are added to `defined`, the next discovery cycle will flag drift until the detected state catches up.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control plane** | The node responsible for orchestrating and managing other nodes, rather than running workloads itself. |
| **Drift** | A divergence between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files rather than manual configuration. |
| **Inventory** | A JSON/YAML file listing all managed nodes, their endpoints, and hardware specs. |
| **Orchestrator** | The system or node that coordinates deployment and configuration across multiple machines. |
| **Playbook** | An Ansible YAML file containing a list of tasks to automate on target nodes. |
| **RAM** | Random Access Memory — the system's working memory measured in gigabytes. |
| **Raphael** | The operator-facing web UI hosted on `ai-master` for homelab management. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access to nodes. |
| **Systemd** | The init system and service manager used on most modern Linux distributions. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:46 AM EST.*
