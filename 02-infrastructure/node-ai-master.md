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
| Registered | `true` |

All endpoint values resolve at runtime from `inventory.json`. The node is reachable and confirmed active by discovery.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by detection. No future services are planned for this node.

### State Semantics

The node's status block follows the homelab's three-state model:

| State | Value | Meaning |
|---|---|---|
| `defined` | `active` | Operator-authored intent |
| `detected` | `active` | Machine-observed reality |
| `future` | `active` | Planned state (no change) |
| `drift` | `none` | No divergence detected |

Because `defined` matches `detected` across status, roles, and services, `ai-master` is in a clean, drift-free state. No remediation playbooks are needed.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document, with the latest inventory snapshot timestamped `2026-12-03T13:50:21Z`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | management access |

Port `8090` is the only application-facing port. SSH access is managed via the standard inventory-resolved port. No other inbound ports are defined.

### Systemd Unit

The `raphael-web.service` unit is the sole systemd-managed service on this node. It is configured as `enabled` (starts on boot) and confirmed `running` by discovery. No additional units, timers, or Docker containers are declared in the profile.

### Fleet Position

`ai-master` sits at the top of the homelab hierarchy as the management brain:

| Node | Role | Relationship |
|---|---|---|
| `ai-master` | control-plane, orchestrator | Manages all nodes |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | Inference target |
| `agx-orin` | tier-2-deep-strategist | Inference target |
| `orin-nano` | registered node | Fleet member |
| `pihole` | registered node | DNS/ad-blocking |

All configuration changes, service deployments, and discovery runs originate from `ai-master`. The node itself runs no model inference — its `loaded_models` array is empty, confirming it is purely an orchestration endpoint.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool used to configure and manage systems via declarative YAML playbooks. |
| **Control Plane** | The management layer responsible for orchestrating, configuring, and monitoring other nodes — as opposed to running workloads itself. |
| **Drift** | A divergence between the operator's defined intent (`defined`) and the machine's observed reality (`detected`). Zero drift means everything matches. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, commonly for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | The component or node that coordinates and automates tasks across a fleet of machines. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes (`ram_gb`). |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port `8090`. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access to the node. |
| **Systemd** | The init system and service manager for Linux; `.service` units define managed processes. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three capital letters (e.g., GPU, SSH, IaC). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:45 AM EST.*
