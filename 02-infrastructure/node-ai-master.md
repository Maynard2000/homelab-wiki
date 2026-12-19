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

The endpoint block is registered (`registered: true`) and resolves dynamically from `inventory.json`. SSH access from `ai-master` to other nodes is the mechanism by which Ansible playbooks reach the fleet.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node. No inference engines (`llama-server`), vector databases (`qdrant`), or RAG endpoints (`raphael-rag`) are hosted here; those live on the worker nodes.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined**: operator-authored intent (authoritative)
- **Detected**: machine-observed reality (read-only, refreshed by discovery)
- **Future**: planned work (excluded from drift calculations)

For `ai-master`, all three states are `active` with `drift: none`, meaning the node is operating exactly as intended with no configuration divergence.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest, using variable interpolation to pull live addresses and specs from the inventory at runtime.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | management access |

Port `8090` is the sole application-facing port. SSH is used for Ansible transport to this node and as the jump point for orchestrating other nodes.

### systemd Unit

The `raphael-web.service` unit is defined as `enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`. No additional systemd units are defined for this node.

### Playbook & Inventory Integration

The node is registered in `profile_infra.yaml` under `nodes.ai-master` with `registered: true`. The inventory snapshot date is `2026-12-03T13:50:21Z`. All hardware specs use `${INVENTORY.ai-master.*}` variable references rather than hardcoded values, ensuring that changes to `inventory.json` propagate automatically without editing the profile manifest.

### Fleet Position

`ai-master` sits at the top of the operational hierarchy:

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

It does not participate in inference. It issues the commands that keep the other nodes configured and running.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The management layer responsible for orchestrating, configuring, and monitoring other nodes — as opposed to doing the actual work. |
| **Drift** | A divergence between the *defined* (intended) state and the *detected* (actual) state of a node. `none` means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files rather than manual configuration. |
| **Inventory** | A JSON file (`inventory.json`) that stores live addresses, credentials, and specs for all registered nodes. |
| **Orchestrator** | The role responsible for issuing playbooks and coordinating configuration across the fleet. |
| **Playbook** | A YAML file in Ansible that defines a sequence of tasks to execute on target nodes. |
| **RAG** | Retrieval-Augmented Generation — a technique that combines LLM inference with a vector database to ground responses in external knowledge. |
| **Raphael** | The homelab's operator-facing web dashboard and knowledge system, hosted on `ai-master` at port `8090`. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access and as Ansible's transport mechanism. |
| **systemd** | The init system and service manager on modern Linux distributions; manages unit files that define how services start and run. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three characters (e.g., GPU, SSH, IaC). |
| **Unit** | A systemd unit file (e.g., `raphael-web.service`) that defines how a service is started, stopped, and monitored. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:20 AM EST.*
