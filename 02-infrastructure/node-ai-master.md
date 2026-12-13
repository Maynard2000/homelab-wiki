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

`raphael-web` is the operator-facing web dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No future services are planned for this node.

### Endpoint & Connectivity

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve from `inventory.json`. The node is registered (`registered: true`) and reachable via SSH for Ansible playbook execution.

### State Semantics

The node follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** — Operator-authored intent; authoritative. Both roles and services are explicitly declared.
- **Detected** — Machine-observed reality; read-only, refreshed by discovery. All defined items are confirmed running.
- **Future** — Planned work; excluded from drift calculations. Currently empty for `ai-master`.

Because defined and detected states are identical, drift is `none`.

## Deployment & Wiring

### Systemd Unit

`raphael-web` runs as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts automatically on boot. The unit is managed through the node's init system (resolved dynamically from `${INVENTORY.ai-master.init}`).

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |
| SSH | `sshd` | SSH (Ansible) |

Port 8090 is the only application-level port. SSH access is required for Ansible orchestration — this node is the Ansible control node that pushes playbooks to `agx-orin`, `maynard-Z170N-Gaming-5`, and other fleet members.

### Ansible Orchestration Role

As the `ansible-orchestrator`, `ai-master` is the launch point for all configuration management. The IaC repository lives at `~/homelab-iac` on this node. Key files:

- **`profile_infra.yaml`** — Master infrastructure profile defining all nodes, roles, services, and drift state.
- **`inventory.json`** — Dynamic inventory providing IP addresses, RAM, OS details, and SSH ports for every node.
- **`ARCHITECTURE.md`** — High-level architecture documentation referencing live addresses resolved from inventory.

The `iac_repo` path (`~/homelab-iac`) and `inventory_source` (`~/homelab-iac/inventory.json`) are both rooted on `ai-master`, confirming it as the single source of truth for infrastructure state.

### Fleet Position

`ai-master` sits at the top of the node hierarchy:

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |

It does not participate in inference. All model serving is delegated downstream. This separation keeps the control plane lightweight and ensures Ansible operations are never starved of resources by GPU workloads.

### Drift Monitoring

The `status` block tracks drift across three dimensions:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | 2 defined | 2 detected | none |
| Services | 1 defined | 1 running | none |

No remediation is required. The node is fully aligned with its declared intent.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuration management and application deployment. Uses YAML-based playbooks to configure remote machines over SSH. |
| **Control Plane** | The management layer of a system responsible for orchestration, configuration, and lifecycle management — as opposed to the data plane, which handles actual workloads. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its specification exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`), including both hostname and domain. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference and training. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init System** | The first process started at boot that manages all other processes. On Linux, typically `systemd`. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and management of services across multiple machines. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. Written in YAML. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with external knowledge retrieval to improve response accuracy. |
| **SSH** | Secure Shell — a cryptographic network protocol for securely accessing and managing remote machines. |
| **Systemd** | The default init system and service manager on most modern Linux distributions. Manages system services via unit files. |
| **Unit** | A systemd unit file defines how a service starts, stops, and behaves. Named with extensions like `.service`. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:33 PM EST.*
