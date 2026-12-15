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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service defined, detected, and running on this node. No future services are planned.

### Model Workloads

`loaded_models: []` — this node hosts zero inference models. It is purely an orchestration and UI host.

## Deployment & Wiring

### Systemd Unit

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts automatically on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **Defined**: Operator-authored intent; authoritative.
- **Detected**: Machine-observed reality; read-only, refreshed by discovery.
- **Future**: Planned work; excluded from drift calculations.

### Network Exposure

Port `8090` is the sole externally accessible port on `ai-master`, serving the Raphael web dashboard. SSH access is available on the configured `ssh_port` for administrative operations and Ansible connectivity.

### Drift Monitoring

The node reports `drift: none` across all dimensions. Defined roles match detected roles exactly (`control-plane`, `ansible-orchestrator`). Defined services match detected services exactly (`raphael-web` on `8090`). Status is `active` in both defined and detected states. This clean drift profile means the node is operating exactly as intended with no configuration divergence.

### Relationship to Other Nodes

| Node | Role | Relationship |
|---|---|---|
| `agx-orin` | edge-ai-worker | Orchestrated by ai-master |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Orchestrated by ai-master |
| `orin-nano` | registered | Orchestrated by ai-master |
| `pihole` | registered | Orchestrated by ai-master |

`ai-master` does not run inference services itself but manages the lifecycle of services across all registered nodes through Ansible playbooks and the `profile_infra.yaml` state manifest.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.lan`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and command execution. |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, commonly used for AI inference. |
| **RAM** | Random Access Memory — volatile working memory; capacity affects how many services and models a node can handle. |
| **Drift** | Divergence between defined (intended) state and detected (actual) state; zero drift means the system matches its specification. |
| **Ansible** | Automation tool that executes playbooks (YAML-defined task lists) to configure and manage remote machines over SSH. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Unit** | A systemd unit file — a configuration file describing a service, mount, timer, or other system resource. |
| **Playbook** | An Ansible YAML file containing ordered tasks to automate configuration across one or more hosts. |
| **Inventory** | The Ansible inventory — a structured list of managed hosts with their addresses, credentials, and group memberships. |
| **Control Plane** | The management layer responsible for orchestrating, monitoring, and configuring other nodes rather than running primary workloads. |
| **Orchestrator** | A system or role that coordinates and automates operations across multiple machines. |
| **Raphael** | The homelab's custom web UI and AI assistant, serving as the operator-facing dashboard on port `8090`. |
| **Schema Version** | A version tag on `profile_infra.yaml` ensuring structural compatibility; currently `1.0`. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 06:36 PM EST.*
