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

The node is **registered** (`registered: true`) in the inventory and is reachable. All endpoint values resolve dynamically from `inventory.json`.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`), declared `enabled` in the defined state, and confirmed `running` in the detected state. No drift exists on this service.

### State Semantics

The node's status follows the three-state model defined in `profile_infra.yaml`:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality — refreshed by discovery.
- **Future** (`active`): Planned state — excluded from drift calculations.

Since all three states align, drift is **none**.

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is `raphael-web.service`, listening on port **8090**. It is declared `enabled` (starts on boot) and confirmed `running` by discovery. No additional systemd units are defined or detected on this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

### Ports at a Glance

| Port | Service | Protocol |
|---|---|---|
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |
| `8090` | raphael-web | HTTP |

### Fleet Context

`ai-master` does not run inference. For comparison, the GPU nodes run:

| Node | Accelerator | Model |
|---|---|---|
| `agx-orin` | Orin (nvgpu) | Qwen4-35B-A3B |
| `maynard-Z170N-Gaming-5` | GTX 1080 Ti | qwen2.5-coder-7b |

`ai-master`'s empty `loaded_models` list confirms it is purely an orchestration and UI host.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | *Infrastructure as Code* — managing servers and services through declarative config files rather than manual setup. |
| **FQDN** | *Fully Qualified Domain Name* — the complete domain name for a host (e.g., `ai-master.home.local`). |
| **SSH** | *Secure Shell* — encrypted protocol for remote terminal access to a machine. |
| **GPU** | *Graphics Processing Unit* — a processor optimized for parallel math, used here for AI inference. |
| **systemd** | The init system and service manager on modern Linux; manages daemons via `.service` unit files. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote machines over SSH. |
| **Drift** | The difference between *defined* intent and *detected* reality. Zero drift means the system matches its declared state. |
| **Defined / Detected / Future** | The three-state model in `profile_infra.yaml`: *defined* = what the operator wants, *detected* = what the machine actually is, *future* = planned changes excluded from drift. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port 8090. |
| **Control plane** | The management layer that orchestrates and monitors other nodes, as opposed to the data plane which handles workloads. |
| **Inventory** | The `inventory.json` file listing all nodes, their IPs, credentials, and hardware specs — the single source of truth for addresses. |
| **Playbook** | An Ansible YAML file containing a list of tasks/roles to execute on target nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:57 PM EST.*
