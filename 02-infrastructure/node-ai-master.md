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

`ai-master` runs a single declared service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing Raphael dashboard — the web UI through which the homelab owner interacts with the fleet. No other services are defined, detected, or planned on this node.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality — refreshed by discovery.
- **Future** (`active`): Planned state — excluded from drift calculations.

Because defined and detected both read `active`, drift is **none**. No reconciliation is needed.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the node from which Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state document that Ansible reads to determine what should be true on each node.

As the orchestrator, `ai-master` holds SSH access to all registered fleet nodes and executes configuration management against them. This makes it the single point of control for the entire homelab.

### Service Deployment

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) bound to port `8090`. Its state is `enabled`, meaning it starts on boot and is currently running. No future services are planned for this node.

### Fleet Position

`ai-master` sits at the top of the fleet hierarchy as the management plane. It does not participate in inference routing or model serving. The inference nodes it manages are:

| Node | Role | Accelerator |
|---|---|---|
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |

Both nodes run `llama-server` on port `8080` for model inference. `ai-master` ensures they are configured correctly but never hosts models itself.

### Drift Monitoring

The homelab's drift detection compares `defined` vs. `detected` across status, roles, and services. For `ai-master`, all three dimensions are in perfect alignment. This is the expected steady state for a healthy control-plane node — any drift here would indicate a configuration mismatch that could cascade across the fleet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The management layer of a system — the component that directs and coordinates other nodes rather than doing the raw work itself. |
| **Drift** | A mismatch between what the operator *intends* (defined) and what the machine *actually is* (detected). Zero drift means everything matches. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a machine (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | The component that automates the coordination, deployment, and lifecycle management of other systems. |
| **RAM** | Random Access Memory — a computer's working memory; capacity determines how many tasks can run simultaneously. |
| **Raphael** | The custom web UI and RAG (Retrieval-Augmented Generation) system built for this homelab, providing the operator dashboard. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a knowledge retrieval step to produce more accurate, grounded answers. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution, used by Ansible to manage fleet nodes. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **TLA** | Three-Letter Acronym — a shorthand term made from the initial letters of each word (e.g., RAM, SSH, IaC). |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:37 AM EST.*
