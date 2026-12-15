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

This is the operator-facing Raphael dashboard. Defined and detected states match — no drift.

### Loaded Models

None. The `loaded_models` array is empty. This node does not serve inference workloads.

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, bound to port `8090`. It is enabled at boot and confirmed running by discovery. No other systemd units are declared in `profile_infra.yaml` for this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) declares the desired state for every node; `ai-master` itself is one of the managed targets.

Key paths:

| Path | Purpose |
|---|---|
| `~/homelab-iac` | IaC repository root |
| `~/homelab-iac/inventory.json` | Live addresses & specs |
| `profile_infra.yaml` | Declared intent per node |

### Drift & State Semantics

The state model uses three layers:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

For `ai-master`, all three layers agree: status is `active`, roles are `control-plane` and `ansible-orchestrator`, and the single service `raphael-web` is running on port `8090`. Drift is **none**.

### Fleet Context

`ai-master` sits alongside the following nodes, none of which run on this host:

| Node | Role | Accelerator |
|---|---|---|
| `agx-orin` | edge-ai-worker | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | GTX 1080 Ti |
| `orin-nano` | (see own page) | (see own page) |
| `pihole` | DNS (see own page) | none |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files instead of manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `ai-master.home.lan`) |
| **GPU** | Graphics Processing Unit — a specialized chip for parallel compute, commonly used for AI inference |
| **RAM** | Random Access Memory — the working memory a machine uses to run processes |
| **SSH** | Secure Shell — encrypted remote-login protocol used to manage servers |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **Ansible** | An automation tool that pushes configuration and commands to remote machines over SSH |
| **Drift** | A mismatch between declared intent (defined) and observed reality (detected) |
| **Orchestrator** | The node or tool that coordinates and automates actions across other machines |
| **Control plane** | The management layer that configures and monitors other nodes, as opposed to doing the actual work |
| **Playbook** | An Ansible file containing a list of tasks to execute on target machines |
| **Inventory** | A JSON/YAML file listing all managed nodes, their addresses, and their specs |
| **Raphael** | The custom web UI/dashboard for this homelab, served by `raphael-web.service` |
| **Inference** | Running a trained AI model to produce outputs (text, images, etc.) |
| **nvgpu** | NVIDIA GPU — used on Jetson boards for accelerated compute |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:18 PM EST.*
