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

This is the operator-facing Raphael dashboard. No other services are defined, detected, or planned. The `loaded_models` list is empty, confirming this node does not host any LLM or inference workloads.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality — refreshed by discovery.
- **Future** (`active`): Planned state — excluded from drift calculations.

Drift is **none**, meaning the node is operating exactly as intended with no divergence between declared and observed state.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative intent document, with the latest inventory snapshot dated `2026-12-03T13:50:21Z`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (dashboard) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Management access |

Port `8090` is the only application-facing port. SSH access is managed via the configured SSH port from inventory.

### Systemd

The `raphael-web.service` unit is enabled at boot and currently running. No other systemd units are defined for this node. As the control plane, `ai-master` relies on its init system (resolved from inventory) to manage the Raphael web service lifecycle.

### Relationship to Other Nodes

`ai-master` does not directly serve inference traffic. Instead, it orchestrates:

- **`agx-orin`** — currently unreachable (drift: present), defined with `qdrant` (6333), `raphael-rag` (8002), and `llama-server` (8080).
- **`maynard-Z170N-Gaming-5`** — active, running `llama-server` on port 8080 with `qwen2.5-coder-7b`.

The orchestrator role means `ai-master` pushes configuration to these nodes but does not proxy or route inference requests through itself.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control plane** | The management layer responsible for orchestrating, configuring, and monitoring other nodes — as opposed to handling data or workload processing. |
| **Drift** | A divergence between the operator's declared intent (`defined`) and the machine's observed reality (`detected`). Zero drift means everything matches. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **LLM** | Large Language Model — an AI model trained on text data to generate, summarize, or reason about language. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and lifecycle of services across multiple machines. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. |
| **Raphael** | The operator-facing web dashboard hosted on `ai-master` at port 8090, providing visibility into the homelab. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions to start, stop, and manage background services. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:14 AM EST.*
