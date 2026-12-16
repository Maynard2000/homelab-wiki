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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service declared in `profile_infra.yaml` for this node, and its detected state confirms it is actively running on port `8090`. No future services are planned.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is an orchestration node, not an inference node.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node for the entire homelab. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered fleet nodes.

The `profile_infra.yaml` file uses a three-state semantics model:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

For `ai-master`, defined and detected states are fully aligned (drift: `none`), meaning the node is operating exactly as intended.

### Service Management

The `raphael-web.service` is managed via systemd (init system resolved from inventory). It is declared as `enabled` in the defined state and confirmed `running` in the detected state. The service listens on port `8090`.

### Fleet Position

| Node | Role | Drift |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1 inference | none |
| `agx-orin` | tier-2 edge AI | present |

`ai-master` sits at the top of the operational hierarchy. It does not participate in inference workloads but is responsible for ensuring all other nodes converge to their defined state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage remote machines over SSH. |
| **Drift** | The difference between *defined* intent and *detected* reality. Zero drift means the node matches its declared configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel workloads like AI inference. |
| **Init system** | The process manager that starts and supervises services at boot (e.g., systemd). |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration on target nodes. |
| **Raphael** | The operator-facing web UI for the homelab, served by `raphael-web.service` on port 8090. |
| **Systemd** | The init system and service manager used on most modern Linux distributions. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three characters (e.g., IaC, GPU). |
| **Variable interpolation** | Substituting `${INVENTORY.node.key}` placeholders with actual values from `inventory.json` at parse time. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:47 AM EST.*
