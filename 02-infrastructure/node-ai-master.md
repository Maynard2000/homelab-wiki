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

`raphael-web` is the operator-facing web dashboard for the Raphael system. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No future services are planned for this node.

### Endpoint

| Field | Source |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve from `inventory.json` at deploy time. The node is registered (`registered: true`) and reachable via SSH for Ansible playbook execution.

### State Semantics

The homelab IaC uses a three-state model defined in `profile_infra.yaml`:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

For `ai-master`, defined and detected are in full alignment. No future roles or services are queued.

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| SSH | ansible access | TCP |

Port 8090 is the only application-facing port. SSH access is used by the Ansible orchestrator role to push playbooks to downstream nodes.

### Systemd

The service runs as `raphael-web.service`, a systemd unit (init system resolved from `${INVENTORY.ai-master.init}`). The unit is set to `enabled`, ensuring it starts on boot.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all configuration management playbooks are issued. The IaC repository lives at `~/homelab-iac`, with `profile_infra.yaml` as the authoritative infrastructure profile and `inventory.json` as the dynamic source for host-specific values (IPs, RAM, OS details, SSH ports).

The `ARCHITECTURE.md` references `DIR-008` for directory structure conventions. Live addresses and specs resolve dynamically — no hardcoded IPs exist in the profile files.

### Relationship to Other Nodes

`ai-master` does not run inference. It orchestrates:

- **`agx-orin`** — Tier-2 deep strategist; runs `qdrant` (6333), `raphael-rag` (8002), `llama-server` (8080) with Qwen4-35B model.
- **`maynard-Z170N-Gaming-5`** — Tier-1 fast tactician; runs `llama-server` (8080) with qwen2.5-coder-7b.

The control plane pushes configuration to these nodes but hosts no model endpoints itself.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers via declarative files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel compute, especially AI inference. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and file transfer. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start. |
| **unit** | A systemd unit file — a configuration file that tells systemd how to start, stop, and monitor a service. |
| **drift** | The difference between defined intent and detected reality. Zero drift means the system matches its specification exactly. |
| **Ansible** | An automation tool that pushes configuration (playbooks) to remote nodes over SSH without requiring agents. |
| **playbook** | An Ansible script defining a sequence of tasks to configure or deploy on target nodes. |
| **control plane** | The node responsible for managing and orchestrating other nodes, rather than doing direct workload computation. |
| **orchestrator** | The role of coordinating deployment and configuration across multiple machines from a central point. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a vector database to ground responses in external knowledge. |
| **inventory.json** | The dynamic data source holding per-node facts (IP, RAM, OS) referenced by variable interpolation in IaC files. |
| **profile_infra.yaml** | The authoritative YAML file declaring each node's hardware, roles, services, and expected state. |
| **x86_64** | The 64-bit instruction set architecture used by most desktop/server Intel and AMD processors. |
| **aarch64** | The 64-bit ARM instruction set architecture, used by the Jetson AGX Orin and Raspberry Pi. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:52 AM EST.*
