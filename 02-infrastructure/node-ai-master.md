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

None. The `loaded_models` array is empty. This node does not run any LLM or inference workloads.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across the entire fleet — it is the single point from which all infrastructure-as-code operations originate.

### Service Management

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) listening on port **8090**. It is set to `enabled`, meaning it starts automatically on boot. Detection confirms it is currently `running`.

### Drift Monitoring

The `profile_infra.yaml` schema tracks three state dimensions for every node:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, all three dimensions align: status is `active` across defined, detected, and future. Drift is `none`. This means the node is operating exactly as intended with no unplanned changes.

### Fleet Context

`ai-master` sits at the top of the fleet hierarchy as the orchestrator. The other registered nodes it manages:

| Node | Role | Accelerator |
|---|---|---|
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `orin-nano` | (see node page) | (see node page) |
| `pihole` | DNS/ad-blocking | none |

Note: `agx-orin` is currently `registered: false` and `unreachable` with drift `present` — it is not under active management at this time.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.lan`) |
| **Drift** | Mismatch between defined intent and detected reality; indicates unplanned changes |
| **Ansible** | Automation tool that pushes configuration to remote nodes via SSH using YAML playbooks |
| **systemd** | Linux init system and service manager; `.service` units are managed by it |
| **LLM** | Large Language Model — AI models like Qwen or Llama that generate text |
| **GPU** | Graphics Processing Unit — hardware accelerator used for AI inference workloads |
| **x86_64** | Standard 64-bit processor architecture used by Intel/AMD desktop and server CPUs |
| **inventory.json** | The source-of-truth file containing live addresses, specs, and credentials for all nodes |
| **profile_infra.yaml** | The declarative profile that maps each node's roles, services, and state semantics |
| **control-plane** | The node responsible for orchestration and management rather than direct workloads |
| **orchestrator** | A system that coordinates and automates tasks across multiple machines |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:12 AM EST.*
