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

All endpoint values resolve at runtime from `inventory.json`. The node is registered and reachable — its detected status is `active`, confirming live connectivity.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — the primary UI through which the homelab owner interacts with the fleet. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No future services are planned for this node.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined**: `active` — operator-authored intent.
- **Detected**: `active` — machine-observed reality, refreshed by discovery.
- **Future**: `active` — planned state, excluded from drift calculations.
- **Drift**: `none` — no divergence between intent and reality.

This clean drift state means no remediation playbooks are needed for `ai-master` at this time.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with an inventory snapshot timestamped `2026-12-03T13:50:21Z`.

Because `ai-master` is the orchestrator, it must have SSH access to all registered fleet nodes. Its own endpoint is defined in `inventory.json` and referenced by every playbook that targets the control plane itself.

### Port Map

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (operator) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (management) |

Port `8090` is the only application-level port. SSH access uses the port defined in inventory. No other inbound ports are declared.

### Systemd

The single service unit is `raphael-web.service`, managed by the system's init system (resolved dynamically from `${INVENTORY.ai-master.init}`). The unit is set to `enabled`, ensuring it starts on boot. No additional systemd units are defined for this node.

### Fleet Context

`ai-master` sits at the top of the node hierarchy. For reference, the fleet it orchestrates includes:

| Node | Role | Drift |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | none |
| `agx-orin` | tier-2-deep-strategist | present |
| `orin-nano` | registered | — |
| `pihole` | registered | — |

The `agx-orin` node currently shows drift (`detected: unreachable` vs. `defined: active`), which `ai-master` would be responsible for diagnosing and remediating via Ansible playbooks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. |
| **Control Plane** | The node responsible for managing and coordinating other nodes, rather than running workloads itself. |
| **Drift** | A mismatch between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel computation, commonly for AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init System** | The first process started at boot that manages all other services (e.g., systemd, SysVinit). |
| **Orchestrator** | The component or node that coordinates deployment and configuration tasks across multiple machines. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The default init system and service manager on most modern Linux distributions. |
| **TLA** | Three-Letter Acronym — a short abbreviation formed from the initial letters of a phrase. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:25 AM EST.*
