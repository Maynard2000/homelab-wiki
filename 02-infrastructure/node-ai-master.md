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

The endpoint block is registered (`registered: true`) and resolves dynamically from the inventory source at `~/homelab-iac/inventory.json`.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing Raphael dashboard — the web UI through which the homelab owner interacts with the fleet. The service is defined as `enabled` (systemd intent) and detected as `running` (observed reality), confirming zero drift on service state.

No other services are defined, detected, or planned for this node. The `future` list is empty, meaning no additional workloads are slated for `ai-master`.

### Model Workloads

`loaded_models: []` — this node hosts no LLM or inference models. For comparison:

| Node | Model | Port |
|---|---|---|
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | `8080` |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` | `8080` |

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed via a dedicated systemd unit (`raphael-web.service`) set to `enabled` state, ensuring it starts on boot. The init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`), consistent with the node's OS configuration.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state document — it defines what each node *should* look like (defined), what it *actually* looks like (detected), and what is *planned* (future).

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

### Drift & Health

The node reports **zero drift** across all dimensions:

- **Status**: defined `active`, detected `active` ✓
- **Roles**: defined matches detected (`control-plane`, `ansible-orchestrator`) ✓
- **Services**: defined `raphael-web` on `8090` matches detected running state ✓

This clean drift state means the node is operating exactly as declared in `profile_infra.yaml` with no configuration divergence.

### Relationship to Other Nodes

`ai-master` does not directly serve inference traffic. Instead, it orchestrates the fleet that does:

- **`maynard-Z170N-Gaming-5`** — Tier-1 fast tactician, runs `qwen2.5-coder-7b` on a GTX 1080 Ti
- **`agx-orin`** — Tier-2 deep strategist, runs `Qwen4-35B-A3B-UD-IQ4_XS` on Jetson AGX Orin (currently unreachable, drift present)
- **`orin-nano`** — registered edge node (specs resolved from inventory)
- **`pihole`** — DNS/network management node

The control plane coordinates all of these through Ansible, with `profile_infra.yaml` acting as the single source of truth for desired state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to machines |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.homelab.local`) |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`); zero drift means the system matches its spec |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages which services start on boot |
| **Ansible** | An automation tool for configuring and managing groups of servers using YAML-based playbooks |
| **Control Plane** | The management layer that orchestrates other nodes rather than doing direct workload computation |
| **LLM** | Large Language Model — AI models trained on text data for generation and reasoning tasks |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, commonly used for AI inference |
| **HTTP** | HyperText Transfer Protocol — the protocol used by web browsers and APIs for communication |
| **YAML** | Yet Another Markup Language — a human-readable data format used for configuration files |
| **Raphael** | The operator-facing web UI hosted on `ai-master` for homelab management |
| **Tier-1 / Tier-2** | Inference priority classes — Tier-1 is fast/low-latency, Tier-2 is deeper/slower reasoning |
| **Playbook** | An Ansible script defining a sequence of tasks to automate on target nodes |
| **Inventory** | The JSON file (`inventory.json`) containing live addresses, specs, and connection details for all nodes |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:30 AM EST.*
