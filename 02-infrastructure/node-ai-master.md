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

The Raphael web UI is the operator's primary interface to the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node. No inference engines (llama-server, qdrant, raphael-rag) are deployed here — those live on the GPU nodes.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined:** Operator-authored intent — authoritative.
- **Detected:** Machine-observed reality — read-only, refreshed by discovery.
- **Future:** Planned work — excluded from drift calculations.

For `ai-master`, all three states are `active`, and drift is `none`. No future services or roles are planned.

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is `raphael-web.service`, bound to port `8090`. It is enabled at boot and confirmed running by discovery. No other systemd units are declared in the node's profile.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state document that Ansible consumes to reconcile defined intent against detected reality.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

### Fleet Position

`ai-master` does not participate in the inference tier. For reference, the GPU nodes it orchestrates are:

| Node | Accelerator | Role |
|---|---|---|
| `agx-orin` | Orin (nvgpu) | edge-ai-worker |
| `maynard-Z170N-Gaming-5` | GTX 1080 Ti | bare-metal-inference |

Both run `llama-server` on port `8080`. `agx-orin` additionally runs `qdrant` (port `6333`) and `raphael-rag` (port `8002`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files rather than manual configuration. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.local`). |
| **Drift** | The difference between defined intent (what should be) and detected reality (what is). Zero drift means the system matches its specification. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote machines over SSH. |
| **Control Plane** | The management layer responsible for orchestrating, monitoring, and configuring other nodes — as opposed to the data plane, which handles actual workloads. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **Raphael** | The homelab's operator-facing web UI and RAG (Retrieval-Augmented Generation) system, providing a dashboard for fleet management. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model's responses are grounded in retrieved documents from a vector store. |
| **LLM** | Large Language Model — a machine learning model trained on vast text data to generate and understand human language. |
| **Playbook** | An Ansible YAML file defining a set of automation tasks to execute against target hosts. |
| **Inventory** | The Ansible (and homelab) record of all managed nodes, their addresses, credentials, and desired state. |
| **x86_64** | The 64-bit instruction set architecture used by most Intel and AMD desktop/server CPUs. |
| **aarch64** | The 64-bit ARM instruction set architecture, used by NVIDIA Jetson modules and Apple Silicon. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:32 AM EST.*
