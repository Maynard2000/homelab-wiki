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
| Systemd unit | `raphael-web.service` |
| Defined state | `enabled` |
| Detected state | `running` |

`raphael-web` is the operator-facing web dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery, meaning it starts automatically on boot and is currently active. No future services are planned for this node.

### Endpoint & Connectivity

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

The node is registered (`registered: true`) and reachable via SSH on its configured port. As the Ansible orchestrator, it initiates connections outward to all other fleet nodes rather than accepting inbound SSH from them.

### State Semantics

The homelab uses a three-state model defined in `profile_infra.yaml`:

- **Defined** — Operator-authored intent; authoritative.
- **Detected** — Machine-observed reality; read-only, refreshed by discovery.
- **Future** — Planned work; excluded from drift calculations.

For `ai-master`, defined and detected states are identical across all dimensions. The `future` list is empty for both roles and services, indicating no planned changes.

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is the only systemd-managed service on this node. It is set to `enabled` (starts on boot) and confirmed `running` by the discovery process. No other units, timers, or socket-activated services are declared.

### Ports

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (HTTP) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (admin) |

Port 8090 is the sole application-facing port. All other fleet management traffic originates from this node outbound via Ansible.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are executed. The IaC repository lives at `~/homelab-iac` and the inventory snapshot is maintained at `~/homelab-iac/inventory.json`. Playbooks target the other registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`, etc.) to configure services, deploy models, and manage lifecycle state.

### Drift Monitoring

The drift status of `none` means the discovery process has verified that every defined role, service, and state matches what is actually observed on the machine. This is checked across:

- **Status**: defined `active` = detected `active`
- **Roles**: defined `[control-plane, ansible-orchestrator]` = detected `[control-plane, ansible-orchestrator]`
- **Services**: defined `raphael-web:8090 enabled` = detected `raphael-web:8090 running`

No drift alerts will fire unless a future discovery run finds a mismatch.

### Relationship to Other Nodes

`ai-master` does not run inference. The inference topology is:

| Node | Role | Model |
|---|---|---|
| `agx-orin` | tier-2-deep-strategist | Qwen4-35B-A3B |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | qwen2.5-coder-7b |

`ai-master` orchestrates these nodes but hosts no model endpoints itself.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that configures and manages systems over SSH using declarative YAML playbooks. |
| **Control plane** | The management layer of a system that issues commands and orchestrates workloads, as opposed to the data plane which executes them. |
| **Drift** | A mismatch between the operator-defined intent (what *should* be running) and the detected reality (what *is* running). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, commonly for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment, configuration, and lifecycle of services across multiple machines. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a knowledge retrieval system to ground responses in factual data. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from the initial letters of three words (e.g., GPU, SSH, IaC). |
| **Unit** | In systemd, a unit is a file that defines a service, timer, socket, or other system resource. `raphael-web.service` is a service unit. |
| **Variable interpolation** | The substitution of placeholder tokens (e.g., `${INVENTORY.ai-master.ram_gb}`) with actual values from a data source like `inventory.json` at parse time. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:12 AM EST.*
