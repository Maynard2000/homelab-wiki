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

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — a web UI that surfaces fleet status, node health, and infrastructure state. It is the only service defined, detected, and running on this node. No future services are planned.

### Model Workloads

`loaded_models: []` — this node hosts zero inference models. It is purely an orchestration and UI host.

## Deployment & Wiring

### Inventory & IaC Integration

`ai-master` is defined in `profile_infra.yaml` under the `nodes` key. Its configuration follows the homelab's three-state semantics:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

For `ai-master`, defined and detected states are fully aligned. Both roles (`control-plane`, `ansible-orchestrator`) and the single service (`raphael-web` on port `8090`) match across both dimensions. Drift is **none**.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with the inventory source at `~/homelab-iac/inventory.json`. Playbooks and profiles in this repo define the desired state for all registered nodes.

### Systemd Unit

The `raphael-web.service` unit manages the web dashboard process. It is configured as `enabled` (starts on boot) and confirmed `running` by discovery. Port `8090` is the sole externally-facing port on this node.

### Fleet Position

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |

`ai-master` sits above the inference tier — it does not compete for GPU resources and instead coordinates the fleet through Ansible and the Raphael dashboard.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **Drift** | The difference between defined (intended) state and detected (actual) state. Zero drift means the system matches its blueprint. |
| **Ansible** | An automation tool that configures and manages machines by executing playbooks — YAML-based scripts that describe desired system state. |
| **Systemd** | The init system and service manager on most modern Linux distributions; it starts, stops, and monitors services via unit files. |
| **Control Plane** | The management layer of a system — the component that orchestrates, monitors, and configures other nodes rather than doing raw computation itself. |
| **Orchestrator** | A role that coordinates multiple systems or services, ensuring they are deployed and maintained according to plan. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. |
| **Inventory** | In Ansible, a structured list of managed nodes and their connection details (IP, SSH port, variables). |
| **Playbook** | An Ansible script (YAML) that defines the sequence of tasks to configure or deploy across target nodes. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port `8090` from `ai-master`. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:52 PM EST.*
