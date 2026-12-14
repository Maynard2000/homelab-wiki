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

The node is **registered** (`registered: true`) in the inventory, meaning it is discoverable and reachable by the Ansible orchestrator.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in the profile and confirmed `running` in detection, with zero drift. No other services are defined, detected, or planned for this node.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This node does not run any LLM or inference workloads.

## Deployment & Wiring

### Ansible Orchestration

As the designated `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued to the rest of the fleet. The canonical IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

### State Semantics

The homelab uses a three-state model for all nodes:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, all three states are aligned: defined `active`, detected `active`, future `active`, with **drift: none**.

### Service Management

The `raphael-web` service is managed via systemd (`raphael-web.service`) and listens on port `8090`. As the control plane, `ai-master` must remain reachable for playbook execution and inventory updates. SSH access is configured via the standard port defined in `inventory.json`.

### Fleet Context

`ai-master` sits at the top of the node hierarchy as the orchestration brain. The fleet it manages includes:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `orin-nano` | (see node profile) | (see node profile) |
| `pihole` | DNS/ad-blocking | none |

All configuration for these nodes is declared in `profile_infra.yaml` and resolved at runtime from `inventory.json`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `ai-master.home.local`) that uniquely identifies a host on the network. |
| **Drift** | The difference between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **Orchestrator** | The node or tool that coordinates and automates configuration across multiple machines — here, Ansible running from `ai-master`. |
| **Control Plane** | The management layer responsible for directing, monitoring, and configuring other nodes, as opposed to doing the actual computation work. |
| **Systemd** | The init system and service manager used on most modern Linux distributions; manages services like `raphael-web.service`. |
| **LLM** | Large Language Model — the AI models (e.g., Qwen, Llama) that run on the GPU-equipped inference nodes, not on `ai-master`. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for AI inference; `ai-master` has none, relying on other nodes for this work. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes across the fleet. |
| **Inventory** | The `inventory.json` file that stores live addresses, specs, and connection details for every node in the homelab. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:11 PM EST.*
