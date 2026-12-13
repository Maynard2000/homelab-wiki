# Compute Node: ai-master

## Purpose & Architecture

`ai-master` is the **control plane and Ansible orchestrator** for the homelab. It is a standard x86_64 machine with no GPU accelerator, serving as the central management node that drives configuration, deployment, and service lifecycle across the rest of the fleet. Its sole defined service is `raphael-web`, the web interface layer, running on port 8090.

Unlike the AI inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), `ai-master` carries no model workloads. Its `loaded_models` list is empty. This is intentional: the node's role is orchestration, not computation. It issues playbooks, manages inventory state, and hosts the Raphael web UI that provides the operator-facing dashboard.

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

Hardware model, RAM, OS, init system, and Docker availability are resolved dynamically from `inventory.json` via variable interpolation in `profile_infra.yaml`. The node has no dedicated GPU — all inference work is offloaded to `agx-orin` (Jetson AGX Orin) and `maynard-Z170N-Gaming-5` (GTX 1080 Ti).

### Service: raphael-web

The single service on this node:

| Property | Value |
|---|---|
| Name | `raphael-web` |
| Port | `8090` |
| Unit | `raphael-web.service` |
| State | enabled / running |

`raphael-web` is the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and detected as `running`, confirming zero drift. No other services are defined or detected on this node.

### Endpoint

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve from `inventory.json` at runtime. The node is registered (`registered: true`) and reachable via SSH on the configured port.

### State Semantics

The node follows the homelab's three-state model:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, defined and detected states are identical across all dimensions. The `future` list is empty — no planned additions.

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| SSH | `sshd` (standard) | SSH |

Port 8090 is the only application-level port. SSH access uses the port defined in `${INVENTORY.ai-master.ssh_port}`.

### Systemd

The service runs as a systemd unit:

- **Unit name:** `raphael-web.service`
- **State:** `enabled` (starts on boot)
- **Detected state:** `running`

No other systemd units are defined for this node. The init system is resolved dynamically from `${INVENTORY.ai-master.init}`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repo lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with an inventory snapshot timestamp of `2026-12-03T13:50:21Z`.

### Fleet Context

`ai-master` sits at the top of the node hierarchy. It does not run inference models itself but orchestrates the nodes that do:

| Node | Role | Key Service |
|---|---|---|
| `ai-master` | control-plane | `raphael-web` :8090 |
| `agx-orin` | edge-ai-worker | `llama-server` :8080 |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | `llama-server` :8080 |

The architecture follows a hub-and-spoke model: `ai-master` manages configuration and serves the UI, while inference workloads are distributed to GPU-equipped nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific node (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **HTTP** | HyperText Transfer Protocol — the foundation of data communication for the web. |
| **Drift** | The difference between defined intent (what should be) and detected reality (what is). Zero drift means perfect alignment. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **Ansible** | An open-source automation tool used here to orchestrate configuration and deployment across the homelab fleet. |
| **Control plane** | The management layer responsible for coordinating, configuring, and monitoring other nodes — as opposed to doing the actual computational work. |
| **Hub-and-spoke** | A network topology where one central node (the hub) manages and communicates with all other nodes (the spokes). |
| **Inventory** | In Ansible terms, a structured list of managed nodes and their connection details. Here, `inventory.json` is the source of truth for IPs, ports, and hardware specs. |
| **Variable interpolation** | Substituting placeholder values (like `${INVENTORY.ai-master.ip}`) with real values from a data source at runtime. |
| **Schema version** | A version tag on a configuration file that ensures tools and operators interpret its structure correctly. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:33 PM EST.*
