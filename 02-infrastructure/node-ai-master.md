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
| Systemd unit | `raphael-web.service` |
| State (defined) | `enabled` |
| State (detected) | `running` |

`raphael-web` is the operator-facing web dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery. No future services are planned for this node.

### Endpoint

| Field | Source |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve from `inventory.json` at deploy time. The node is registered (`registered: true`) and reachable via SSH for Ansible playbook execution.

### State Semantics

The homelab uses a three-state model defined in `profile_infra.yaml`:

- **Defined** — Operator-authored intent; authoritative.
- **Detected** — Machine-observed reality; read-only, refreshed by discovery.
- **Future** — Planned work; excluded from drift calculations.

For `ai-master`, defined and detected states are fully aligned. No future roles or services are queued.

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is the only systemd-managed service on this node. It is configured as `enabled` (starts on boot) and confirmed `running` by discovery. The unit name follows the homelab convention of `<service-name>.service`.

### Ports

| Service | Port | Protocol |
|---|---|---|
| `raphael-web` | `8090` | HTTP |

Port 8090 is the sole externally-facing port on `ai-master`. SSH access (port from `${INVENTORY.ai-master.ssh_port}`) is used for Ansible orchestration but is not listed as a managed service.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the single source of truth for node roles, services, and drift detection.

### Drift Detection

Drift is computed by comparing `defined` vs. `detected` states. For `ai-master`:

- **Status drift**: none (`active` = `active`)
- **Role drift**: none (`control-plane`, `ansible-orchestrator` match)
- **Service drift**: none (`raphael-web` defined and running)

No remediation playbooks are needed. The node is in a clean, converged state.

### Relationship to Other Nodes

`ai-master` does not run inference. It orchestrates:

- `agx-orin` — runs `qdrant` (6333), `raphael-rag` (8002), `llama-server` (8080) with Qwen4-35B model
- `maynard-Z170N-Gaming-5` — runs `llama-server` (8080) with qwen2.5-coder-7b
- `orin-nano` and `pihole` — registered in inventory, managed from this node

All configuration flows from `ai-master` outward. The node itself is the root of trust for the homelab's declarative state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing systems via declarative playbooks. |
| **Control plane** | The management layer that orchestrates and monitors other nodes, as opposed to running workloads itself. |
| **Drift** | A mismatch between defined (intended) state and detected (actual) state on a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific machine (e.g., `ai-master.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Inventory** | A structured file (`inventory.json`) listing all nodes, their addresses, and hardware specs. |
| **Orchestrator** | The component or node that coordinates deployment and configuration across multiple machines. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target nodes. |
| **RAM** | Random Access Memory — the system's working memory, measured here in GB. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern combining a language model with a vector database for knowledge retrieval. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access, used by Ansible to reach nodes. |
| **Systemd** | The default init system and service manager on most modern Linux distributions. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of exactly three letters (e.g., GPU, RAM). |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:32 AM EST.*
