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

All address and spec values resolve at runtime from `inventory.json`. The IaC repo lives at `~/homelab-iac`, and the inventory snapshot is timestamped `2026-12-03T13:50:21Z`.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing Raphael dashboard — the web UI through which the homelab owner interacts with the fleet. No other services are defined, detected, or planned for this node.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined** (`active`) — operator-authored intent; authoritative.
- **Detected** (`active`) — machine-observed reality; refreshed by discovery.
- **Future** (`active`) — planned state; excluded from drift calculations.
- **Drift** (`none`) — no divergence between defined and detected.

## Deployment & Wiring

### Ports

`ai-master` exposes exactly one port:

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |

No inference ports (e.g., `8080` for llama-server, `6333` for Qdrant, `8002` for Raphael RAG) are bound on this node. Those ports belong to `agx-orin` and `maynard-Z170N-Gaming-5`.

### Systemd

The service is managed via `raphael-web.service`, a systemd unit file. The unit is set to `enabled`, meaning it starts automatically on boot. The detected state confirms it is currently `running`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The `iac_repo` path `~/homelab-iac` contains the playbooks, inventory, and `profile_infra.yaml` that define desired state for all registered nodes.

### Inventory Integration

`ai-master` is registered (`registered: true`) in the inventory. Its hardware specs use variable interpolation (e.g., `${INVENTORY.ai-master.ram_gb}`) rather than hardcoded values, keeping the YAML declarative and the actual values centralized in `inventory.json`. This pattern is consistent across all nodes in the fleet.

### Relationship to Other Nodes

| Node | Role | Relationship |
|---|---|---|
| `agx-orin` | edge-ai-worker | Orchestrated by ai-master |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Orchestrated by ai-master |
| `orin-nano` | registered | Orchestrated by ai-master |
| `pihole` | registered | Orchestrated by ai-master |

`ai-master` does not run inference, does not host vector databases, and does not serve RAG endpoints. It is purely the brain that tells the other nodes what to run and how to configure them.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The management layer responsible for orchestrating, deploying, and monitoring workloads — as opposed to the data plane, which handles actual computation. |
| **Drift** | A divergence between the operator-defined desired state and the machine-detected actual state. `none` means they match. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. `ai-master` has none. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **Inventory** | In Ansible, a structured list of managed nodes with their addresses, credentials, and group assignments. Here, `inventory.json`. |
| **Orchestrator** | The component or node that initiates and coordinates actions across other nodes — here, `ai-master` issuing playbooks. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model's output is grounded by retrieving relevant documents from a vector store. |
| **Systemd** | The init system and service manager for most modern Linux distributions. Units like `raphael-web.service` are managed by it. |
| **x86_64** | The 64-bit CPU architecture used by most Intel and AMD desktop/server processors. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:09 AM EST.*
