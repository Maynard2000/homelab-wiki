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

All endpoint values resolve at runtime from `inventory.json`. The node is **registered** (`registered: true`) and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing Raphael dashboard — the web UI through which the homelab owner interacts with the fleet. Defined and detected states match exactly.

### Loaded Models

None. The `loaded_models` array is empty. This node does not run any LLM or inference workloads.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node target all registered fleet members. The `profile_infra.yaml` file serves as the single source of truth for node intent (defined state), service definitions, and drift detection logic.

### Drift Detection Model

The homelab uses a three-state model:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, all three states are aligned (`drift: none`), meaning the node is operating exactly as intended with no configuration divergence.

### Port Map

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (operator) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (management) |

No outbound-only or inter-node ports are defined for this host beyond standard SSH orchestration traffic.

### Systemd

The sole service unit is `raphael-web.service`, managed via systemd (init system resolved from inventory). The unit is set to `enabled`, ensuring it starts on boot.

### Playbook Integration

As the Ansible orchestrator, `ai-master` does not run fleet-targeting playbooks against itself in the traditional sense. Instead, it *issues* playbooks to other nodes. Its own configuration is managed through the same `profile_infra.yaml` and `inventory.json` pipeline, ensuring self-consistency.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.lan`) that uniquely identifies a machine on the network. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and command execution. |
| **Drift** | Divergence between defined intent (what *should* be) and detected reality (what *is*). Zero drift means perfect alignment. |
| **Orchestrator** | The node that issues commands and playbooks to other machines, coordinating fleet-wide configuration. |
| **Control Plane** | The management layer responsible for directing, monitoring, and configuring other nodes — as opposed to doing the actual work. |
| **systemd** | The init system and service manager on modern Linux; handles starting, stopping, and enabling services at boot. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference workloads. |
| **LLM** | Large Language Model — an AI model capable of text generation, reasoning, and code completion. |
| **inventory.json** | The canonical file listing all homelab nodes, their IPs, hardware specs, and connection details. |
| **profile_infra.yaml** | The declarative YAML file defining each node's roles, services, and expected state — the "intent" document. |
| **Playbook** | An Ansible script (YAML-based) that automates configuration tasks across target machines. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:15 AM EST.*
