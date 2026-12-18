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

The node is registered (`registered: true`) and reachable. All endpoint values resolve at runtime from `inventory.json`.

### Services

`ai-master` runs a single service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the Raphael web UI — the operator-facing dashboard for the homelab. It is the only service defined and detected on this node. No future services are planned.

### State Semantics

The node follows the homelab's three-state model:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

For `ai-master`, defined and detected states are fully aligned. No drift exists.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file references this inventory via variable interpolation (`${INVENTORY.ai-master.*}`), meaning live addresses and specs are never hardcoded — they resolve dynamically at playbook execution time.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the sole application-facing port. SSH access uses the port defined in inventory.

### Systemd

The `raphael-web.service` unit is enabled at boot and currently running. No other systemd units are defined for this node's role.

### Playbook & Inventory Integration

The node's configuration is declared in `profile_infra.yaml` under the `ai-master` key. The inventory snapshot date is `2026-12-03T13:50:21Z`. Because `ai-master` is both the orchestrator and a managed node, its own profile is subject to the same drift-detection pipeline as all other fleet nodes — defined roles and services are compared against detected state on each discovery cycle.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by ai-master |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by ai-master |
| `orin-nano` | registered node | Managed by ai-master |
| `pihole` | DNS | Managed by ai-master |

`ai-master` does not run inference services itself. It delegates all model workloads to GPU-equipped nodes and focuses on fleet coordination, configuration management, and serving the Raphael dashboard.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **Ansible** | An automation tool that uses YAML-based playbooks to configure and manage multiple machines from a central orchestrator. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.local`). |
| **Drift** | A mismatch between defined intent (what the config says should be) and detected reality (what the machine actually reports). Zero drift means perfect alignment. |
| **Defined / Detected / Future** | The three-state model used in `profile_infra.yaml`: *defined* is operator intent, *detected* is observed reality, *future* is planned but not yet implemented. |
| **Control Plane** | The management layer responsible for orchestrating, monitoring, and configuring other nodes — as opposed to running workloads directly. |
| **Systemd** | The init system and service manager for Linux; `.service` units define how daemons start, stop, and restart. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel workloads like AI inference. `ai-master` has none. |
| **Inventory** | In Ansible, the structured list of managed hosts and their connection details. Here, `inventory.json` is the single source of truth for IPs, ports, and hardware specs. |
| **Variable Interpolation** | Substituting placeholders like `${INVENTORY.ai-master.ip}` with real values at runtime, keeping configs portable and DRY. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:09 AM EST.*
