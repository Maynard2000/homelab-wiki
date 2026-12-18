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

All endpoint values resolve at runtime from `inventory.json`. The node is registered and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service declared in `profile_infra.yaml` for this node. No future services are planned.

### Status & Drift

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | `control-plane`, `ansible-orchestrator` | same | none |
| Services | `raphael-web` | `raphael-web` | none |
| Loaded models | `[]` | `[]` | none |

Zero drift across all dimensions. The node is fully converged — operator intent matches observed reality.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible orchestrator** for the homelab. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered fleet nodes.

Key orchestration artifacts:

- **`profile_infra.yaml`** — declares defined/detected/future state for every node; serves as the single source of truth for role assignments, service definitions, and drift tracking.
- **`inventory.json`** — provides live addresses, specs, and variable interpolation targets.
- **`ARCHITECTURE.md`** — documents the overall homelab architecture and directory structure.

### Systemd Units

The node runs `raphael-web.service` on port `8090`. This is the sole systemd-managed service declared for `ai-master`. The unit is in `enabled` state (starts on boot) and confirmed `running` by discovery.

### Fleet Position

`ai-master` sits at the top of the management hierarchy:

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane / orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

It does not run inference workloads. All model serving is delegated to the GPU nodes. This separation keeps the control plane lightweight and ensures orchestration tasks are never starved by compute-heavy inference jobs.

### Network Exposure

The only network-exposed service is `raphael-web` on port `8090`. No other ports are declared. SSH access uses the port defined in `inventory.json` (`${INVENTORY.ai-master.ssh_port}`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a machine (e.g., `ai-master.home.lan`). |
| **GPU** | Graphics Processing Unit — a specialized chip for parallel computation, commonly used for AI inference. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **systemd** | The init system and service manager on most modern Linux distributions; controls which services start at boot. |
| **Drift** | The gap between what you *declared* a system should look like (defined) and what it *actually* looks like (detected). Zero drift = fully converged. |
| **Control plane** | The management layer that orchestrates and configures other machines, as opposed to doing the actual work. |
| **Ansible** | An automation tool that pushes configuration and commands to remote machines over SSH using YAML playbooks. |
| **Playbook** | A YAML file containing a set of tasks Ansible executes against target nodes. |
| **Inventory** | A JSON/YAML file listing all managed nodes, their addresses, and their properties. |
| **Raphael** | The custom web UI and RAG system built for this homelab; `raphael-web` is the dashboard served from `ai-master`. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents before answering, improving accuracy. |
| **Tier-1 / Tier-2** | Role hierarchy: tier-1 nodes handle fast, tactical inference; tier-2 nodes handle deeper strategic reasoning tasks. |
| **Loaded models** | The list of AI models currently resident in memory on a node. `ai-master` has none — it only orchestrates. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:24 PM EST.*
