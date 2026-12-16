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

### State Semantics

The node's status block follows the homelab's three-state model:

| State | Value | Meaning |
|---|---|---|
| `defined` | active | Operator-authored intent |
| `detected` | active | Machine-observed reality |
| `future` | active | Planned state |
| `drift` | none | No divergence |

Because `defined` matches `detected` with zero drift, `ai-master` is fully converged. No remediation playbooks are needed.

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is managed via systemd:

- **Unit**: `raphael-web.service`
- **Port**: `8090`
- **State**: `enabled` (starts on boot) and confirmed `running` in detection

No other systemd units are declared for this node. The absence of inference-related units (no `llama-server`, no `qdrant`, no `raphael-rag`) is intentional — those services are deployed to the GPU nodes.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest, with `ai-master`'s own entry defining its roles, services, and expected status.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the only application-facing port. SSH access uses the port defined in inventory.

### Playbook Targets

As orchestrator, `ai-master` pushes configuration to all registered nodes. Currently registered nodes include `maynard-Z170N-Gaming-5` and `orin-nano`. The node `agx-orin` is currently unregistered (`registered: false`) and unreachable, so it is excluded from active orchestration until re-registered.

### Network Position

`ai-master` sits on the internal network and is reachable via its inventory-defined IP and FQDN. It does not expose inference endpoints — any client needing LLM access must target `maynard-Z170N-Gaming-5` (port `8080`, model `qwen2.5-coder-7b`) or `agx-orin` (port `8080`, model `Qwen4-35B-A3B-UD-IQ4_XS`, currently unreachable).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control Plane** | The management layer that orchestrates and monitors other nodes, as opposed to running workloads itself. |
| **Drift** | A divergence between the operator-defined desired state and the machine-detected actual state. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **LLM** | Large Language Model — an AI model capable of text generation and reasoning tasks. |
| **Orchestrator** | The component or node responsible for coordinating and dispatching tasks across a fleet. |
| **RAG** | Retrieval-Augmented Generation — a technique combining a vector database with an LLM for knowledge-grounded responses. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The default init system and service manager on most modern Linux distributions. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:46 AM EST.*
