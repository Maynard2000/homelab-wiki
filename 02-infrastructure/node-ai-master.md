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

The `raphael-web` service is the operator-facing dashboard — the primary UI through which the homelab owner interacts with the fleet. It is the only service on this node, reinforcing its role as a lightweight control plane rather than a workload host.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined**: `active` — operator-authored intent.
- **Detected**: `active` — machine-observed reality, refreshed by discovery.
- **Future**: `active` — planned state, excluded from drift calculations.
- **Drift**: `none` — no divergence between intent and reality.

This clean drift state means no remediation playbooks are needed for `ai-master` at this time.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state document, with the latest snapshot timestamped `2026-12-03T13:50:21Z`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the sole application-facing port. SSH access is managed via the standard port defined in inventory.

### Systemd Unit

The `raphael-web.service` unit is enabled at boot and currently running. No additional systemd units are defined for this node in `profile_infra.yaml`.

### Playbook & Discovery Flow

1. **Inventory resolution**: `inventory.json` provides live addresses, specs, and connection details.
2. **Profile declaration**: `profile_infra.yaml` defines desired roles, services, and state.
3. **Discovery refresh**: Automated discovery populates `detected` fields by probing the node.
4. **Drift check**: Defined vs. detected is compared; `future` is excluded.
5. **Remediation**: If drift is detected, targeted playbooks are issued from `ai-master` to reconcile.

Since drift is `none`, the current cycle requires no action.

### Relationship to Other Nodes

| Node | Role | Relationship |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by `ai-master` |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by `ai-master` |
| `orin-nano` | (registered) | Managed by `ai-master` |
| `pihole` | (registered) | Managed by `ai-master` |

`ai-master` does not run inference services itself. It orchestrates the fleet that does.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuration management, application deployment, and orchestration. Uses YAML-based playbooks. |
| **Control Plane** | The management layer of a system — responsible for directing, monitoring, and configuring other nodes rather than running primary workloads. |
| **Drift** | A divergence between the *defined* (desired) state and the *detected* (actual) state of a node. Zero drift means everything matches intent. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference and training. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and management of other systems. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. |
| **Raphael** | The operator-facing web dashboard hosted on `ai-master` at port `8090`, serving as the primary UI for homelab interaction. |
| **SSH** | Secure Shell — a cryptographic network protocol for secure remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Manages services via `.service` unit files. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:39 PM EST.*
