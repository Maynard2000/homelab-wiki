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

All endpoint values resolve at runtime from `inventory.json`. The node is **registered** (`registered: true`), meaning it is an active, discoverable member of the fleet.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No other services are defined, detected, or planned for this node.

### Model Workloads

`loaded_models: []` — this node hosts **zero models**. It is purely an orchestration and UI host. For comparison:

| Node | Model | Port |
|---|---|---|
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | `8080` |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` | `8080` |

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is managed by the system init system (resolved from `${INVENTORY.ai-master.init}`). It is configured as `enabled`, meaning it starts on boot. The service listens on port **8090**.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document, with an inventory snapshot timestamped `2026-12-03T13:50:21Z`.

### Drift Monitoring

The state semantics in `profile_infra.yaml` define three layers:

- **Defined**: Operator-authored intent; authoritative.
- **Detected**: Machine-observed reality; read-only, refreshed by discovery.
- **Future**: Planned work; excluded from drift calculations.

For `ai-master`, all three layers agree — `defined: active`, `detected: active`, `future: active`, `drift: none`. This is a clean node with no configuration drift.

### Fleet Context

`ai-master` is one of several registered nodes. The fleet includes `pihole` (DNS), `maynard-Z170N-Gaming-5` (tier-1 inference), `orin-nano` (edge), and `agx-orin` (tier-2 inference, currently unreachable with drift present). `ai-master` is the stable anchor — always active, always in sync.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.homelab.local`). |
| **Drift** | The gap between defined intent and detected reality. `drift: none` means they match perfectly. |
| **Ansible** | An automation tool used to configure and manage multiple machines from a central orchestrator. |
| **Systemd** | The init system and service manager on modern Linux; manages how services start, stop, and restart. |
| **Control plane** | The node responsible for managing and coordinating other nodes, rather than doing direct work. |
| **GPU / Accelerator** | A specialized processor for parallel workloads like AI inference. `ai-master` has none. |
| **Inventory** | The `inventory.json` file that holds live addresses, specs, and connection details for all fleet nodes. |
| **Playbook** | An Ansible script that automates configuration tasks across nodes in the fleet. |
| **Raphael** | The homelab's AI assistant system; `raphael-web` is its operator-facing UI on port 8090. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:32 PM EST.*
