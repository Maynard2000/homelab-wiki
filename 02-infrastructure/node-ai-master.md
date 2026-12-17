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

This is the operator-facing Raphael dashboard — the web UI through which the homelab owner interacts with the fleet. No other services are defined, detected, or planned for this node.

### State Semantics

The node's status block follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality — read-only, refreshed by discovery.
- **Future** (`active`): Planned state — excluded from drift calculations.

All three states agree, yielding **drift: none**. This is the cleanest possible status — no divergence between what the operator wants and what the machine is doing.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible orchestrator for the entire fleet. The IaC repository lives at `~/homelab-iac` and contains:

- **`profile_infra.yaml`** — the declarative node profile defining roles, services, hardware specs, and state semantics for every node.
- **`inventory.json`** — the live inventory source providing IP addresses, SSH ports, FQDNs, RAM, OS, and other runtime-resolved values.
- **`ARCHITECTURE.md`** — high-level architecture documentation referencing directory structure (`DIR-008`).

Playbooks authored on `ai-master` target the other registered nodes (`maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`) via SSH using the endpoint details resolved from inventory.

### Service Deployment

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) bound to port `8090`. It is declared as `enabled` (starts on boot) and confirmed `running` by discovery. No future services are planned for this node.

### Fleet Position

| Node | Role | Drift |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1 inference | none |
| `agx-orin` | tier-2 edge worker | present |
| `orin-nano` | registered | — |
| `pihole` | registered | — |

`ai-master` is the only node with zero drift and zero loaded models — it is pure orchestration. The `agx-orin` node currently shows drift (`defined: active`, `detected: unreachable`), making `ai-master`'s clean state the reliable anchor for fleet management.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via SSH. Playbooks are written in YAML and pushed from a control node to targets. |
| **Control Plane** | The management layer of a system — the node or process that orchestrates, configures, and monitors other nodes rather than doing direct work itself. |
| **Drift** | The divergence between *defined* state (what the operator intends) and *detected* state (what the machine is actually doing). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.lan`), as opposed to a bare hostname. |
| **Fleet** | The collective set of all managed nodes in the homelab. |
| **IaC** | Infrastructure as Code — the practice of declaring and managing infrastructure through machine-readable config files (YAML, JSON) rather than manual setup. |
| **Orchestrator** | The component or node that coordinates deployment and configuration tasks across multiple targets. On this homelab, `ai-master` fulfills this role via Ansible. |
| **Raphael** | The operator-facing web UI for the homelab, served by `raphael-web.service` on port `8090` from `ai-master`. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access and for Ansible to communicate with target nodes. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Services are defined as `.service` unit files. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three letters (e.g., RAM, SSH, IaC). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:17 PM EST.*
