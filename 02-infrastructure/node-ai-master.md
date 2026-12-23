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

[Drift](/glossary#drift) status is **none** — defined intent matches detected reality across all dimensions (status, roles, services).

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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable via SSH on its configured port and is registered in the homelab inventory (`registered: true`).

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery. No other services are defined, detected, or planned for this node.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is an orchestration node, not an inference node.

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is managed via systemd:

- **Unit**: `raphael-web.service`
- **Port**: `8090`
- **State**: `enabled` (starts on boot)

The unit file is managed through the Ansible orchestrator role that `ai-master` itself fulfills. Configuration changes flow through playbooks in the `~/homelab-iac` repository.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac` and contains:

- `profile_infra.yaml` — the canonical node profile and state definitions
- `inventory.json` — live addresses, specs, and variable resolution source
- Playbooks for service deployment and configuration management

The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) reflects the last full discovery pass.

### Ports

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (HTTP) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (management) |

No outbound-only ports are defined. The node does not expose inference endpoints.

### Drift Monitoring

The state semantics in `profile_infra.yaml` define three dimensions:

- **defined**: Operator-authored intent; authoritative.
- **detected**: Machine-observed reality; read-only, refreshed by discovery.
- **future**: Planned work; excluded from drift calculations.

For `ai-master`, all three dimensions align — `drift: none`. The `future` arrays for roles, services, and status are all empty, indicating no planned changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **Drift** | The divergence between defined intent (what you declared) and detected reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. `ai-master` has none. |
| **HTTP** | HyperText Transfer Protocol — the protocol used by web browsers and APIs to communicate. `raphael-web` serves on port 8090. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions. It starts, stops, and monitors services like `raphael-web.service`. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation made of three letters (e.g., IaC, GPU, SSH). |
| **Variable interpolation** | Replacing a placeholder like `${INVENTORY.ai-master.ip}` with its actual value from `inventory.json` at parse time. Keeps sensitive or volatile data out of static config files. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. `ai-master` issues these to the fleet. |
| **Inventory** | The structured record (`inventory.json`) of all nodes, their addresses, hardware specs, and runtime variables. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:27 PM EST.*
