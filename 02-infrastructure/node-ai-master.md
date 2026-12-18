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

This is the **Raphael web UI** — the operator-facing dashboard that surfaces fleet status, drift reports, and node health. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No other services are defined or detected on this node.

### Loaded Models

None. The `loaded_models` array is empty. This is by design — `ai-master` is an orchestration node, not an inference node.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible orchestrator** for the entire homelab. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered fleet members.

Key orchestration artifacts:

- **`profile_infra.yaml`** — declares defined/detected/future state for every node, including `ai-master` itself. This is the single source of truth for intent vs. reality.
- **`inventory.json`** — provides live addresses, hardware specs, and variable interpolation targets.
- **`ARCHITECTURE.md`** — documents the overall homelab topology and directory structure.

### Systemd Unit

The `raphael-web.service` unit manages the Raphael dashboard on port `8090`. It is configured as `enabled`, meaning it starts on boot. The detected state confirms it is currently `running`.

### Drift Monitoring

The `state_semantics` block in `profile_infra.yaml` defines three dimensions:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, all three dimensions align: status is `active` across defined, detected, and future. Drift is `none`. This makes `ai-master` a clean reference node — what you declared is what's running.

### Fleet Position

| Node | Role | Drift |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1 inference | none |
| `agx-orin` | tier-2 edge worker | present |

`ai-master` and `maynard-Z170N-Gaming-5` are both drift-free. `agx-orin` has drift (`defined: active`, `detected: unreachable`), making `ai-master` the reliable anchor for fleet management operations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.lan`). |
| **Drift** | The gap between *defined* intent (what you declared) and *detected* reality (what's actually running). Zero drift means perfect alignment. |
| **Defined / Detected / Future** | Three-state model in `profile_infra.yaml`: *defined* is your authored intent, *detected* is observed reality, *future* is planned but not yet active. |
| **Systemd** | The init system and service manager on most modern Linux distributions. Units (`.service` files) define how daemons start, stop, and restart. |
| **Ansible** | An agentless automation tool that uses SSH and YAML playbooks to configure remote machines. `ai-master` is the node that runs these playbooks. |
| **Control Plane** | The management layer of a system — the node that coordinates, configures, and monitors other nodes rather than doing raw computation itself. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. `ai-master` has none. |
| **Raphael** | The operator-facing web dashboard for the homelab, served by `raphael-web.service` on port `8090`. |
| **`inventory.json`** | The live inventory file that resolves variable placeholders (like `${INVENTORY.ai-master.ip}`) into real values at runtime. |
| **`profile_infra.yaml`** | The declarative infrastructure profile that defines roles, services, and expected state for every node in the fleet. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:29 PM EST.*
