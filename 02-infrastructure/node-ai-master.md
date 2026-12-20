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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node. No inference engines, vector databases, or RAG services are hosted here; those live on `agx-orin` and `maynard-Z170N-Gaming-5`.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web :8090 | raphael-web :8090 (running) | none |
| Models | (empty) | (empty) | none |

Zero drift across all dimensions. The node is fully converged.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state manifest — it defines what each node *should* look like, and discovery refreshes the *detected* state for drift comparison.

### Systemd Units

The node runs `raphael-web.service` as a systemd-managed unit on port `8090`. This is the sole service unit defined for `ai-master`. The init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`).

### Network Exposure

| Port | Service | Access |
|---|---|---|
| `8090` | `raphael-web` | Operator dashboard |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Management access |

No inference ports (e.g., `8080` for llama-server, `6333` for Qdrant, `8002` for Raphael RAG) are exposed on this node — those are bound to the GPU-equipped compute nodes.

### Playbook & Inventory Flow

1. **Inventory source**: `~/homelab-iac/inventory.json` — single source of truth for IPs, ports, hardware specs.
2. **State manifest**: `profile_infra.yaml` — declarative intent with `defined`, `detected`, and `future` state blocks per node.
3. **Drift detection**: Automated comparison of `defined` vs. `detected` across status, roles, and services. `future` entries are excluded from drift calculations.
4. **Execution**: Playbooks run from `ai-master` against the full fleet. The node itself is managed like any other target but carries the additional responsibility of being the launch point.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by ai-master; currently unreachable (drift: present) |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by ai-master; active, running qwen2.5-coder-7b |
| `orin-nano` | (registered) | Managed by ai-master |
| `pihole` | (registered) | Managed by ai-master |

`ai-master` does not run inference but orchestrates the nodes that do. The `ARCHITECTURE.md` references `DIR-008` for directory structure conventions, with live addresses and specs resolving dynamically from `inventory.json` and `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. It is agentless, using SSH for communication. |
| **Control plane** | The management layer of a system responsible for orchestration, configuration, and lifecycle decisions — as opposed to the data plane, which handles actual workloads. |
| **Drift** | The difference between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Zero drift means full convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`), including both hostname and domain. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference and training workloads. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment, configuration, and management of other systems. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a retrieval system (like a vector database) to ground responses in external knowledge. |
| **SSH** | Secure Shell — a cryptographic network protocol for securely accessing and managing remote machines over an unsecured network. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. It manages system services via unit files (e.g., `raphael-web.service`). |
| **x86_64** | A 64-bit processor architecture (also called amd64) used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:40 PM EST.*
