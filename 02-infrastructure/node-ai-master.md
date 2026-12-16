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

All address and port values resolve at runtime from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service declared on this node. No future services are planned.

### State Semantics

The node's status block follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality — refreshed by discovery.
- **Future** (`active`): Planned state — excluded from drift calculations.

Because defined and detected both read `active`, drift is **none**. The `loaded_models` list is empty, confirming this node runs no inference workloads.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative intent document, with the latest snapshot dated `2026-12-03T13:50:21Z`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `${INVENTORY.ai-master.ssh_port}` | SSH (Ansible transport) | TCP |
| `8090` | `raphael-web` | HTTP |

SSH is the primary transport for Ansible playbook execution. Port `8090` serves the Raphael web dashboard to the operator's browser.

### Systemd Units

The node uses the init system declared in `${INVENTORY.ai-master.init}` (resolved from inventory). The single managed unit is:

- **`raphael-web.service`** — declared `enabled`, detected `running`. This ensures the Raphael web UI starts on boot and is currently operational.

### Playbook & Inventory Flow

1. `inventory.json` holds live addresses, specs, and connection details for all nodes.
2. `profile_infra.yaml` interpolates those values via `${INVENTORY.<node>.<key>}` syntax to produce a declarative profile.
3. Ansible playbooks, issued from `ai-master`, read the profile and push configuration to target nodes.
4. Discovery refreshes the `detected` state, enabling drift comparison against `defined` intent.

### Relationship to Other Nodes

`ai-master` does not run inference. It orchestrates:

- **`agx-orin`** — currently `unreachable` with drift present; runs Qdrant, Raphael-RAG, and llama-server when online.
- **`maynard-Z170N-Gaming-5`** — active, running `qwen2.5-coder-7b` on port `8080`.
- **`orin-nano`** — registered edge node.
- **`pihole`** — registered DNS node.

All fleet-wide configuration flows through `ai-master` as the single orchestration point.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The management layer responsible for orchestrating, monitoring, and configuring other nodes — as opposed to running workloads itself. |
| **Drift** | The difference between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **Inventory** | In Ansible, a structured list of target machines and their connection details. Here, `inventory.json` is the source of truth for all node addresses and specs. |
| **Orchestrator** | The component or node that coordinates and dispatches tasks (playbooks, deployments) to other nodes in the fleet. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. |
| **Raphael** | The custom web UI and RAG (Retrieval-Augmented Generation) system built for this homelab, providing the operator dashboard and knowledge retrieval pipeline. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a knowledge retrieval system (like a vector database) to produce more accurate, grounded responses. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote terminal access, used here as Ansible's transport layer. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Unit** | In systemd, a unit file defines a service, mount, timer, or other system resource. `raphael-web.service` is a service unit. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures like aarch64. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:15 PM EST.*
