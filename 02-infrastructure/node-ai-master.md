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

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for interacting with the homelab's AI stack. It is the only service on this node, reinforcing its role as a lightweight control plane rather than a workload host.

### State Semantics

The node's status block follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality, refreshed by discovery.
- **Future** (`active`): Planned state, excluded from drift calculations.

All three align, yielding **drift: none**. No remediation is needed.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state manifest, with the latest inventory snapshot dated `2026-12-03T13:50:21Z`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | management access |

Port `8090` is the sole application-facing port. SSH access is managed via the standard port defined in inventory.

### Systemd Unit

The `raphael-web.service` unit is defined as `enabled`, meaning it starts on boot. The detected state confirms it is currently `running`. No additional systemd units are declared for this node.

### Playbook & Inventory Integration

`ai-master` does not run inference services, so it has no `llama-server`, `qdrant`, or `raphael-rag` units. Those are deployed to `agx-orin` and `maynard-Z170N-Gaming-5` via playbooks orchestrated from this node. The `loaded_models: []` field confirms no model weights are stored or served locally.

### Fleet Position

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |

`ai-master` sits above the inference tier — it does not compete for GPU resources and instead manages the lifecycle of the nodes that do.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control Plane** | The management layer responsible for orchestrating, monitoring, and coordinating other nodes — as opposed to running primary workloads. |
| **Drift** | A mismatch between defined intent (what the operator wants) and detected reality (what the machine is actually doing). `none` means full alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel computation, commonly for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Inventory** | A structured file (`inventory.json`) containing the addresses, credentials, and specs of all managed nodes. |
| **Orchestrator** | The role responsible for issuing commands and playbooks to other nodes, coordinating fleet-wide operations. |
| **Playbook** | A YAML file in Ansible that defines a set of tasks to automate on target nodes. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes. |
| **Raphael** | The operator-facing web UI and RAG system for the homelab, hosted on `ai-master` (web) and `agx-orin` (RAG backend). |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a vector database to ground responses in retrieved documents. |
| **SSH** | Secure Shell — the protocol used for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager for most modern Linux distributions; manages unit files that define how services start and run. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures like aarch64. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:09 PM EST.*
