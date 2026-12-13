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
| State | enabled (defined) / running (detected) |

This is the operator-facing web dashboard for the Raphael system. It is the only service declared on `ai-master`, reinforcing the node's narrow mandate: manage the fleet, don't run models.

### Endpoint & Connectivity

| Field | Source |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve from `inventory.json`. The node is registered (`registered: true`) and reachable via SSH for Ansible playbook execution.

### State Semantics

The node follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, defined and detected states are fully aligned. No future roles or services are planned.

## Deployment & Wiring

### Systemd Unit

`raphael-web` runs as a systemd-managed service (`raphael-web.service`) with `state: enabled`, meaning it starts automatically on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative intent document, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

### Port Map

| Port | Service | Node |
|---|---|---|
| `8090` | `raphael-web` | `ai-master` |

No other ports are declared. The node does not expose inference endpoints, vector database ports, or RAG API ports — those are handled by `agx-orin` (ports `6333`, `8002`, `8080`) and `maynard-Z170N-Gaming-5` (port `8080`).

### Drift Monitoring

Drift is computed by comparing `defined` vs. `detected` across status, roles, and services. For `ai-master`, drift is **none**. Any divergence — a stopped service, an unexpected role, a missing unit — would surface here first, since this node is the orchestrator that runs discovery.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files instead of manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname (e.g., `ai-master.lan`). |
| **GPU** | Graphics Processing Unit — a chip optimized for parallel math, used for AI inference. |
| **RAM** | Random Access Memory — the working memory a computer uses while running. |
| **SSH** | Secure Shell — encrypted remote login protocol used to manage servers. |
| **Systemd** | The init system and service manager on most modern Linux distros; handles starting/stopping services. |
| **Drift** | The gap between what you *intended* a system to look like and what it *actually* looks like. |
| **Orchestrator** | The node or tool that coordinates configuration and deployments across multiple machines. |
| **Control Plane** | The management layer that directs other nodes, as opposed to doing raw compute work itself. |
| **Playbook** | An Ansible file describing a sequence of tasks to automate on remote machines. |
| **Inventory** | A JSON/YAML file listing all nodes, their addresses, and their properties. |
| **Defined / Detected / Future** | The three-state model: *defined* = intent, *detected* = reality, *future* = planned. |
| **Schema Version** | A version tag on a config file so tools know which format to expect. |
| **Variable Interpolation** | Replacing placeholders like `${INVENTORY.ai-master.ip}` with real values at runtime. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:07 AM EST.*
