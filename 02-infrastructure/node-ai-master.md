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

All address fields resolve at render time from the canonical `inventory.json` snapshot (`2026-12-03T13:50:21Z`). The node is **registered** (`registered: true`), meaning discovery and drift-checking are active.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No future services are planned for this node.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality — refreshed by discovery.
- **Future** (`active`): Planned state — excluded from drift calculations.

Because defined and detected both read `active`, drift is **none**. The `loaded_models` array is empty, confirming this node serves no inference workloads.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks and profiles (including `profile_infra.yaml`) are authored and maintained on this node, making it the single source of truth for fleet configuration.

### Service Management

The `raphael-web` service is managed via systemd (`raphael-web.service`) and listens on port **8090**. It is set to `enabled`, ensuring it starts on boot. No additional ports, reverse-proxy rules, or container bindings are declared for this node in the canonical profile.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in the inference tier structure (`tier-1-fast-tactician`, `tier-2-deep-strategist`) that governs `maynard-Z170N-Gaming-5` and `agx-orin` respectively. Its role is purely operational: drive Ansible, host the dashboard, and maintain inventory state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing fleets of machines using declarative YAML playbooks. |
| **Drift** | The difference between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Inventory** | The canonical JSON file (`inventory.json`) that records every node's IP, SSH port, FQDN, and hardware specs. |
| **Orchestrator** | The node responsible for issuing commands and playbooks to other nodes in the fleet. |
| **Raphael** | The homelab's custom web UI and AI assistant system, serving as the operator's primary dashboard. |
| **systemd** | The init system and service manager used on most modern Linux distributions; manages services via unit files. |
| **TLA** | Three-Letter Acronym — a short abbreviation formed from initial letters (e.g., IaC, FQDN). |
| **Unit file** | A systemd configuration file (e.g., `raphael-web.service`) that defines how a service starts, stops, and restarts. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:25 PM EST.*
